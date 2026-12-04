# ==============================================================================
# Advanced Orbital Workflow - CONSOLE EDITION (v25 - Midpoint of Half-Curves)
# ==============================================================================
import slicer
import qt
import logging
import numpy as np
import os
import urllib.request
import shutil
import vtk
from scipy.interpolate import splev, splprep
import re

# --- Define the Logic Class (all the "heavy lifting") ---
class AdvancedOrbitalWorkflowLogic:
    def __init__(self, gui):
        self.gui = gui

    def undo_runs(self):
        logging.info("Cleaning up all generated 'Run' nodes...")
        shNode = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        sceneItemID = shNode.GetSceneItemID()
        childIDs = vtk.vtkIdList()
        shNode.GetItemChildren(sceneItemID, childIDs)
        for i in range(childIDs.GetNumberOfIds()):
            itemID = childIDs.GetId(i)
            if shNode.GetItemName(itemID).startswith("Run"):
                shNode.RemoveItem(itemID)

    def undo_all(self):
        logging.info("Cleaning up ALL generated nodes...")
        self.undo_runs()
        blueprint_nodes = slicer.util.getNodesByClass("vtkMRMLMarkupsNode")
        for node in blueprint_nodes:
            if "orbit bisecting line" in node.GetName() or node.GetName() in ["FHP", "Sagittal", "Frontal", "OBH_L", "OBH_R", "OBB_L", "OBB_R", "SOM_L", "SOM_R", "IOM_L", "IOM_R", "MOM_L", "MOM_R", "LOM_L", "LOM_R", "DLOM_L", "DLOM_R", "L_tangent", "R_tangent", "MW_offset_L", "MW_offset_R", ]:
                slicer.mrmlScene.RemoveNode(node)

    def run_script_with_error_handling(self, script_function, *args):
        try: return script_function(*args)
        except Exception as e:
            slicer.util.errorDisplay(f"An error occurred: {e}", 30)
            logging.error(f"Error during script execution: {e}", exc_info=True)
            return None

    def _execute_script1(self):
        source_node = slicer.util.getFirstNodeByName('Guyomarch_hard_tissue')
        if not source_node: raise ValueError("Node 'Guyomarch_hard_tissue' not found. Please load it first.")
        lm_names=['orR','orL','poR','poL','n','dlomR','dlomL','dL','dR']
        lms={}; [lms.update({lbl:pos}) for lbl in lm_names if (idx:=source_node.GetControlPointIndexByLabel(lbl))!=-1 and (pos:=np.zeros(3),source_node.GetNthControlPointPositionWorld(idx,pos),True)[0] is not None]
        if len(lms)!=len(lm_names): raise ValueError(f"Missing one or more required landmarks from: {lm_names}")
        fhp_pts=np.array([lms['orR'],lms['orL'],lms['poR'],lms['poL']]); cent=fhp_pts.mean(axis=0)
        _,_,vh=np.linalg.svd(fhp_pts-cent); fhp_n=vh[2]
        fhp=slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsPlaneNode","FHP"); fhp.SetCenter(cent); fhp.SetNormal(fhp_n); fhp.GetDisplayNode().SetSelectedColor(0,1,1)
        or_mid,po_mid=0.5*(lms['orR']+lms['orL']),0.5*(lms['poR']+lms['poL']); ap_d=or_mid-po_mid
        ap_d-=np.dot(ap_d,fhp_n)*fhp_n; ap_d/=np.linalg.norm(ap_d); sp_n=np.cross(fhp_n,ap_d)
        sag=slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsPlaneNode","Sagittal"); sag.SetCenter(lms['n']); sag.SetNormal(sp_n); sag.GetDisplayNode().SetSelectedColor(1,0,1)
        mid_dlom=(lms['dlomR']+lms['dlomL'])/2.0; fp_n=np.cross(fhp_n,sp_n)
        fp=slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsPlaneNode","Frontal"); fp.SetCenter(mid_dlom); fp.SetNormal(fp_n); fp.GetDisplayNode().SetSelectedColor(1,1,0)
        po_v=lms['poR']-lms['poL']; ln_d=po_v-np.dot(po_v,fhp_n)*fhp_n; ln_d/=np.linalg.norm(ln_d)
        ln_l=slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsLineNode","L orbit bisecting line"); ln_l.AddControlPoint(lms['dL']-ln_d*50); ln_l.AddControlPoint(lms['dL']+ln_d*50); ln_l.GetDisplayNode().SetSelectedColor(0,1,0)
        ln_r=slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsLineNode","R orbit bisecting line"); ln_r.AddControlPoint(lms['dR']-ln_d*50); ln_r.AddControlPoint(lms['dR']+ln_d*50); ln_r.GetDisplayNode().SetSelectedColor(1,0.5,0)
        slicer.app.processEvents()
        return True

    def _execute_script2(self):
        def unit(v): return v/np.linalg.norm(v) if np.linalg.norm(v) > 1e-9 else v
        def goc_line(name):
            node = slicer.util.getFirstNodeByName(name)
            if node: slicer.mrmlScene.RemoveNode(node)
            return slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsLineNode", name)
        def ln_pts(ln): p0,p1=np.zeros(3),np.zeros(3); ln.GetNthControlPointPositionWorld(0,p0); ln.GetNthControlPointPositionWorld(1,p1); return p0,p1
        def cl_pts(P0,u,Q0,v): w0=P0-Q0;a,b,c=np.dot(u,u),np.dot(u,v),np.dot(v,v);d,e=np.dot(u,w0),np.dot(v,w0);den=a*c-b*b;s,t=(b*e-c*d)/den if abs(den)>1e-9 else(-d,0.0); return P0+s*u,Q0+t*v
        fhp=slicer.util.getFirstNodeByName('FHP');sag=slicer.util.getFirstNodeByName('Sagittal');src=slicer.util.getFirstNodeByName('Guyomarch_hard_tissue')
        if not all([fhp,sag,src]): raise ValueError("Missing blueprint nodes from Step 2.")
        si,lr,ap=unit(fhp.GetNormal()),unit(sag.GetNormal()),unit(np.cross(unit(fhp.GetNormal()),unit(sag.GetNormal())))
        def lm(lbl): idx=src.GetControlPointIndexByLabel(lbl);pos=np.zeros(3);assert idx!=-1,f"'{lbl}' not found.";src.GetNthControlPointPositionWorld(idx,pos);return pos
        lines=[('SOM_L','skL',lr,'L'),('IOM_L','orL',lr,'L'),('MOM_L','dL',si,'L'),('LOM_L','ekL',si,'L'),('DLOM_L','dlomL',ap,'L'),
               ('SOM_R','skR',lr,'R'),('IOM_R','orR',lr,'R'),('MOM_R','dR',si,'R'),('LOM_R','ekR',si,'R'),('DLOM_R','dlomR',ap,'R')]
        for n,l,d,s in lines:
            ln,c=goc_line(n),lm(l);ln.AddControlPoint(c-d*37.5);ln.AddControlPoint(c+d*37.5)
            clr=[1,.7,.2] if s=='L' else [.2,.7,1];ln.GetDisplayNode().SetSelectedColor(clr);ln.GetDisplayNode().SetColor(clr)
        slicer.app.processEvents()
        obb_l_node = goc_line("OBB_L"); obb_l_node.AddControlPoint(lm("ekL")); obb_l_node.AddControlPoint(lm("dL"))
        obb_r_node = goc_line("OBB_R"); obb_r_node.AddControlPoint(lm("ekR")); obb_r_node.AddControlPoint(lm("dR"))
        for s in "LR":
            som_node=slicer.util.getFirstNodeByName(f"SOM_{s}");iom_node=slicer.util.getFirstNodeByName(f"IOM_{s}")
            if not som_node or not iom_node: raise ValueError(f"Could not find SOM_{s} or IOM_{s} to calculate OBH.")
            S0,S1=ln_pts(som_node); I0,I1=ln_pts(iom_node)
            p_s,p_i=cl_pts(S0,unit(S1-S0),I0,unit(I1-I0)); obh_node = goc_line(f"OBH_{s}"); obh_node.AddControlPoint(p_s); obh_node.AddControlPoint(p_i)
        slicer.app.processEvents()
        return True

    def _execute_create_tangents(self):
        for side in ['L', 'R']:
            for name in (f"{side}_tangent", f"MW_offset_{side}"):
                n = slicer.util.getFirstNodeByName(name)
                if n: slicer.mrmlScene.RemoveNode(n)

        lmk_n = slicer.util.getFirstNodeByName("Guyomarch_hard_tissue")
        if not lmk_n: raise ValueError("'Guyomarch_hard_tissue' not found. Run Step 1 first.")

        def unit(v):
            v = np.array(v, dtype=float); n = np.linalg.norm(v)
            return v / n if n > 1e-9 else v

        def get_pos(lbl):
            idx = lmk_n.GetControlPointIndexByLabel(lbl)
            if idx == -1: return None
            pos = [0, 0, 0]; lmk_n.GetNthControlPointPositionWorld(idx, pos)
            return np.array(pos)

        poR, poL, n_lmk = get_pos('poR'), get_pos('poL'), get_pos('n')
        if any(p is None for p in (poR, poL, n_lmk)): raise ValueError("Landmarks 'poR', 'poL', 'n' are required.")

        v_r = unit(poR - poL)
        v_a_raw = n_lmk - (poR + poL) / 2.0
        v_a = unit(v_a_raw - np.dot(v_a_raw, v_r) * v_r) # Anterior
        v_s = unit(np.cross(v_r, v_a)) # Superior

        for side in ['L', 'R']:
            orbit_curve = slicer.util.getFirstNodeByName(f"{side}_orbit")
            bisect_line = slicer.util.getFirstNodeByName(f"{side} orbit bisecting line")
            if not orbit_curve or orbit_curve.GetNumberOfControlPoints() < 3:
                raise ValueError(f"Closed curve '{side}_orbit' with >2 points is required for M&W.")
            if not bisect_line:
                raise ValueError(f"'{side} orbit bisecting line' not found. Run Step 2 first.")

            bl_p0 = np.zeros(3)
            bisect_line.GetNthControlPointPositionWorld(0, bl_p0)

            pts = slicer.util.arrayFromMarkupsControlPoints(orbit_curve)
            tck, u = splprep([pts[:, i] for i in range(3)], s=0, per=True)
            uu = np.linspace(u.min(), u.max(), 600)
            x, y, z = splev(uu, tck, der=0)
            interp = np.c_[x, y, z]

            # Project points onto the Superior-Inferior axis to find where they cross the bisecting line
            proj_si = np.dot(interp - bl_p0, v_s)
            
            # Find indices where the curve crosses the bisecting line plane
            crossings = np.where(np.diff(np.sign(proj_si)) != 0)[0]
            if len(crossings) < 2:
                raise ValueError(f"Could not find two intersections between {side}_orbit and bisecting line.")
            
            # Take the first two crossings (medial and lateral intersections)
            c1, c2 = crossings[0], crossings[1]
            if c1 > c2: c1, c2 = c2, c1
            
            # Slice the curve into two continuous arcs between the intersections
            arc1 = interp[c1:c2]
            arc2 = np.vstack((interp[c2:], interp[:c1]))
            
            # Determine which arc is superior based on mean v_s projection
            if np.mean(arc1 @ v_s) > np.mean(arc2 @ v_s):
                sup_arc = arc1
                inf_arc = arc2
            else:
                sup_arc = arc2
                inf_arc = arc1

            # Midpoint of the half-curves (the dead center of the supra/infraorbital rims)
            sup_mid = sup_arc[len(sup_arc) // 2]
            inf_mid = inf_arc[len(inf_arc) // 2]

            tangent_node = slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsLineNode", f"{side}_tangent")
            t_vec = unit(inf_mid - sup_mid)
            
            # Draw tangent
            tangent_node.AddControlPoint(sup_mid - t_vec * 3.0)
            tangent_node.AddControlPoint(inf_mid + t_vec * 3.0)
            dnode = tangent_node.GetDisplayNode()
            dnode.SetSelectedColor(1.0, 0.5, 0.0)
            dnode.SetColor(1.0, 0.5, 0.0)

            logging.info(f"{side}_tangent created: sup_mid={sup_mid.round(2)}, inf_mid={inf_mid.round(2)}")

        slicer.app.processEvents()
        return True

    def _execute_script3(self, run_id, model_key, model_urls, statusLabel, si_method, ml_method, ap_method):
        method_str=f"SI-{si_method[0]}_ML-{ml_method[0]}_AP-{ap_method[0]}";run_name=f"Run{run_id}_{model_key.replace(' ','_')}_{method_str}"
        logging.info(f"--- Creating {run_name} ---");statusLabel.text="Starting...";slicer.app.processEvents()
        def unit(v):v=np.array(v,dtype=float);n=np.linalg.norm(v);return v/n if n>1e-9 else v
        def get_pos(n,lbl):idx=n.GetControlPointIndexByLabel(lbl);pos=[0,0,0];assert idx!=-1,f"'{lbl}' not found!";n.GetNthControlPointPositionWorld(idx,pos);return np.array(pos)
        side_sfx='_L' if 'Left' in model_key else '_R';side_lbl=side_sfx.replace('_','');sex='Male' if 'Male' in model_key else 'Female'
        
        # Download and Load Scene FIRST to get Globe Radius
        scene_path=os.path.join(slicer.app.temporaryPath,f"{model_key.replace(' ','_')}.mrb")
        statusLabel.text="Downloading...";slicer.app.processEvents();urllib.request.urlretrieve(model_urls[model_key],scene_path)
        statusLabel.text="Loading...";slicer.app.processEvents();before=set(slicer.util.getNodes().values())
        if not slicer.util.loadScene(scene_path,{"clear":False}):raise RuntimeError("loadScene failed.")
        newly_loaded_nodes=list(set(slicer.util.getNodes().values())-before)
        shNode=slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        runFolder=shNode.CreateFolderItem(shNode.GetSceneItemID(),run_name)
        
        oa_p,op_p,xf_orig=None,None,None
        for n in newly_loaded_nodes:
            shNode.SetItemParent(shNode.GetItemByDataNode(n),runFolder)
            if n.IsA("vtkMRMLLinearTransformNode") and "EyeTransform" in n.GetName():xf_orig=n
            elif n.IsA("vtkMRMLMarkupsFiducialNode"):
                idx_oa=n.GetControlPointIndexByLabel(f"oa{side_lbl}")
                if idx_oa!=-1:pos=[0,0,0];n.GetNthControlPointPositionWorld(idx_oa,pos);oa_p=np.array(pos)
                idx_op=n.GetControlPointIndexByLabel(f"op{side_lbl}")
                if idx_op!=-1:pos=[0,0,0];n.GetNthControlPointPositionWorld(idx_op,pos);op_p=np.array(pos)
        if not xf_orig or oa_p is None:raise ValueError("Missing 'EyeTransform' or 'oa' from loaded model.")
        
        # Calculate Target
        lmk_n=slicer.util.getFirstNodeByName("Guyomarch_hard_tissue");obh=slicer.util.getFirstNodeByName(f"OBH{side_sfx}");obb=slicer.util.getFirstNodeByName(f"OBB{side_sfx}")
        if not all([lmk_n,obh,obb]): raise ValueError("Missing measurement nodes from Step 4.")
        poR,poL,n_lmk=get_pos(lmk_n,'poR'),get_pos(lmk_n,'poL'),get_pos(lmk_n,'n')
        v_r,v_a_r=unit(poR-poL),n_lmk-(poR+poL)/2.0;v_a=unit(v_a_r-np.dot(v_a_r,v_r)*v_r);v_s=unit(np.cross(v_r,v_a))
        
        if si_method=="Kazuta et al. 2022":
            coeffs={"Male":{"L":0.585,"R":0.572},"Female":{"L":0.544,"R":0.536}}
            p_si=get_pos(lmk_n,f'sk{side_lbl}')-v_s*(coeffs[sex][side_lbl]*obh.GetLineLengthWorld())
        else: 
            p_si=get_pos(lmk_n,f'sk{side_lbl}')-v_s*(0.441*obh.GetLineLengthWorld())
        p_ml=get_pos(lmk_n,f'd{side_lbl}')+(-v_r if side_sfx=='_L' else v_r)*(0.576*obb.GetLineLengthWorld())
        
        if ap_method!="Mautner and Wilkinson 2003":
            if ap_method=="Kazuta et al. 2022":
                coeffs={"Male":{"L":0.392,"R":0.391},"Female":{"L":0.370,"R":0.372}}
                p_ap=get_pos(lmk_n,f'dlom{side_lbl}')+v_a*(coeffs[sex][side_lbl]*obh.GetLineLengthWorld())
            else:
                p_ap=get_pos(lmk_n,f'dlom{side_lbl}')+v_a*(0.513*obh.GetLineLengthWorld())
            A,b=np.array([v_s,v_r,v_a]),np.array([np.dot(v_s,p_si),np.dot(v_r,p_ml),np.dot(v_a,p_ap)])
            target=np.linalg.solve(A,b)
        else:
            # Mautner & Wilkinson
            tangent_node = slicer.util.getFirstNodeByName(f"{side_lbl}_tangent")
            if not tangent_node:
                raise ValueError(f"'{side_lbl}_tangent' not found. Click 'Create M&W Tangent Lines' first.")
            tp0, tp1 = np.zeros(3), np.zeros(3)
            tangent_node.GetNthControlPointPositionWorld(0, tp0)
            tangent_node.GetNthControlPointPositionWorld(1, tp1)
            tangent_mid = (tp0 + tp1) / 2.0
            t_dir = unit(tp1 - tp0)
            
            R = np.linalg.norm(oa_p - op_p) / 2.0 if op_p is not None else 12.0
            
            initial_line_pt = np.linalg.lstsq(np.array([v_s, v_r]), np.array([np.dot(v_s, p_si), np.dot(v_r, p_ml)]), rcond=None)[0]
            
            # Solve for target (anterior pole position) such that distance to tangent is 3.88
            # We want dist(initial_line_pt + R*v_a + s*v_a, tangent) = 3.88
            w0      = (initial_line_pt + R * v_a) - tp0
            c       = v_a - np.dot(v_a, t_dir) * t_dir
            w0_perp = w0 - np.dot(w0, t_dir) * t_dir

            A = float(np.dot(c, c))
            B = float(2.0 * np.dot(w0_perp, c))
            C = float(np.dot(w0_perp, w0_perp) - 3.88**2)

            disc = B*B - 4*A*C
            if disc < 0 or A < 1e-9:
                raise ValueError("M&W constraint has no solution — check orbit curve and SI/ML measurements.")

            sqrt_disc = np.sqrt(disc)
            s_lo = (-B - sqrt_disc) / (2*A)
            s_hi = (-B + sqrt_disc) / (2*A)
            s_final = max(s_lo, s_hi, key=lambda s: np.dot((initial_line_pt + (R+s)*v_a) - tangent_mid, v_a))
            target = initial_line_pt + (R + s_final) * v_a

            # Diagnostic visual offset
            diag = slicer.util.getFirstNodeByName(f"MW_offset_{side_lbl}")
            if diag: slicer.mrmlScene.RemoveNode(diag)
            diag = slicer.mrmlScene.AddNewNodeByClass("vtkMRMLMarkupsLineNode", f"MW_offset_{side_lbl}")
            v_to_t = target - tp0
            proj_len = np.dot(v_to_t, t_dir)
            proj_pt = tp0 + proj_len * t_dir
            diag.AddControlPoint(proj_pt)
            diag.AddControlPoint(target)
            dn = diag.GetDisplayNode()
            dn.SetSelectedColor(1, 0, 1); dn.SetColor(1, 0, 1)

            logging.info(f"M&W {side_lbl}: target={target.round(2)}, |offset|={np.linalg.norm(target - proj_pt):.2f} mm, R={R:.2f}")

        t_v=target-oa_p
        x_mat=vtk.vtkMatrix4x4();xf_orig.GetMatrixTransformToParent(x_mat)
        t_mat=vtk.vtkMatrix4x4();[t_mat.SetElement(i,3,t_v[i]) for i in range(3)]
        vtk.vtkMatrix4x4.Multiply4x4(t_mat,x_mat,x_mat);xf_orig.SetMatrixTransformToParent(x_mat)
        statusLabel.text=f"SUCCESS! Created '{run_name}'.";
        
        self.gui.lastRunSettings = {
            "model": model_key.split(" ")[0],
            "si": si_method,
            "ml": ml_method,
            "ap": ap_method
        }
        return True

    def _execute_script4(self,run_id):
        def get_predicted_pos(node, label_prefix):
            if not node: return None
            idx = node.GetControlPointIndexByLabel(label_prefix)
            if idx == -1: return None
            pos = np.zeros(3); node.GetNthControlPointPositionWorld(idx, pos)
            return pos

        def get_truth_pos(node, label_prefix):
            if not node: return None
            idx = node.GetControlPointIndexByLabel(f"true_{label_prefix}")
            if idx == -1: return None
            pos = np.zeros(3); node.GetNthControlPointPositionWorld(idx, pos)
            return pos
            
        def dist_pt_ln(pt, ln_node):
            if pt is None or ln_node is None: return "N/A"
            p1,p2=np.zeros(3),np.zeros(3)
            ln_node.GetNthControlPointPositionWorld(0,p1); ln_node.GetNthControlPointPositionWorld(1,p2)
            line_vec=p2-p1; point_vec=pt-p1; line_len_sq=np.dot(line_vec,line_vec)
            if line_len_sq < 1e-9: return np.linalg.norm(point_vec)
            t = np.dot(point_vec, line_vec) / line_len_sq
            closest_point = p1 + t * line_vec
            return f"{np.linalg.norm(pt - closest_point):.2f}"

        true_n = slicer.util.getFirstNodeByName("Guyomarch_soft_tissue")
        if not true_n: raise ValueError("Ground truth node 'Guyomarch_soft_tissue' not found.")
        
        shNode = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        pred_l = slicer.util.getFirstNodeByName("Left Eyeball lmrks")
        pred_r = slicer.util.getFirstNodeByName("Right Eyeball lmrks")
        if not pred_l or not pred_r:
            raise ValueError("Could not find 'Left Eyeball lmrks' and/or 'Right Eyeball lmrks' nodes.")

        left_folder_item = shNode.GetItemParent(shNode.GetItemByDataNode(pred_l))
        if not left_folder_item: raise ValueError("Could not find parent folder for 'Left Eyeball lmrks'.")
        
        folder_name = shNode.GetItemName(left_folder_item)
        
        model_match = re.search(r"Run\d+_(?P<model>Female|Male)_", folder_name)
        report_column_text = model_match.group('model') if model_match else f"Run {run_id}"

        methods_match = re.search(r"SI-(?P<si>.)_ML-(?P<ml>.)_AP-(?P<ap>.)", folder_name)
        methods = methods_match.groupdict() if methods_match else {}

        results = []
        for side_sfx, pred_node in [('L', pred_l), ('R', pred_r)]:
            for lmk_prefix in ['oa', 'op', 'os', 'oi', 'om', 'ol', 'p']:
                label = f"{lmk_prefix}{side_sfx}"
                t_p = get_truth_pos(true_n, label)
                p_p = get_predicted_pos(pred_node, label)
                dist = f"{np.linalg.norm(t_p - p_p):.2f}" if t_p is not None and p_p is not None else "N/A"
                results.append((f"{label}_error", dist, report_column_text))
        
        if methods:
            si_method_is_G = methods['si'] == 'G'
            ml_method_is_G = methods['ml'] == 'G'
            ap_method_uses_dlom = methods['ap'] in ['G', 'K']

            for side_sfx in ['L', 'R']:
                true_oa_pos = get_truth_pos(true_n, f"oa{side_sfx}")
                pred_oa_pos = get_predicted_pos(pred_l if side_sfx == 'L' else pred_r, f"oa{side_sfx}")
                
                line_checks = {
                    'DLOM': ap_method_uses_dlom, 'SOM': si_method_is_G, 'IOM': si_method_is_G,
                    'LOM': ml_method_is_G, 'MOM': ml_method_is_G
                }
                
                for line_prefix, should_check in line_checks.items():
                    if should_check:
                        line_node_name = f"{line_prefix}_{side_sfx}"
                        line_node = slicer.util.getFirstNodeByName(line_node_name)
                        if line_node:
                            pred_dist = dist_pt_ln(pred_oa_pos, line_node)
                            results.append((f"pred_{line_prefix}-{side_sfx}-oa{side_sfx}", pred_dist, report_column_text))
                            true_dist = dist_pt_ln(true_oa_pos, line_node)
                            results.append((f"true_{line_prefix}-{side_sfx}-oa{side_sfx}", true_dist, report_column_text))

        return results

# --- Define the GUI Widget Class ---
class AdvancedOrbitalWorkflowGUI(qt.QWidget):
    def __init__(self,parent=None):
        super(AdvancedOrbitalWorkflowGUI,self).__init__(parent)
        self.logic = AdvancedOrbitalWorkflowLogic(self)
        self.runCounter = 1
        self.setup()
        
        slicer.mrmlScene.AddObserver(slicer.mrmlScene.NodeAddedEvent, self.onAPMethodChanged)
        slicer.mrmlScene.AddObserver(slicer.mrmlScene.NodeRemovedEvent, self.onAPMethodChanged)
        
        self.onAPMethodChanged()
        self.onRefreshValidation(silent=True)

    def setup(self):
        self.setWindowTitle("Advanced Orbital Workflow");self.mainLayout=qt.QVBoxLayout(self)
        self.hard_tissue_url="https://github.com/user-attachments/files/27900137/Guyomarch_hard_tissue.mrk.json";self.soft_tissue_url="https://github.com/user-attachments/files/27900157/Guyomarch_soft_tissue.mrk.json"
        self.model_urls={"Female Left":"https://drive.google.com/uc?export=download&id=1IO2-DIroRDhs84rBsQc1srfuzDFyRy2g","Female Right":"https://drive.google.com/uc?export=download&id=1-QCnBmAdogNQLweVzcdVd_SVd3oImz85","Male Left":"https://drive.google.com/uc?export=download&id=120wrETZx5o0-0CwAzldF07ZnFKNgn-Km","Male Right":"https://drive.google.com/uc?export=download&id=1D2ZakWhd6jefyFT-EN3ECdNqVolpi9Ak"}
        self._setup_sections();self._setup_connections()

    def _setup_sections(self):
        self.loadHardTissueButton=qt.QPushButton("Download/Load Hard Tissue Lmks");box1=self._create_collapsible_box("Setup 1: Load Data");box1.layout().addRow(self.loadHardTissueButton);self.mainLayout.addWidget(box1)
        self.runStep1Button=qt.QPushButton("Create Blueprint Planes");box2=self._create_collapsible_box("Setup 2: Create Blueprint");box2.layout().addRow(self.runStep1Button);self.mainLayout.addWidget(box2)
        box3=self._create_collapsible_box("Setup 3: Place Anatomical Landmarks");box3.layout().addRow(qt.QLabel("<b>USER ACTION:</b>\n- Place 'ekL'/'ekR' in 'Guyomarch_hard_tissue'.\n- If using M&W, also draw 'L_orbit' and 'R_orbit' curves."));self.mainLayout.addWidget(box3)
        self.runStep2Button=qt.QPushButton("Create Orbital Measurements");box4=self._create_collapsible_box("Setup 4: Create Measurements");box4.layout().addRow(self.runStep2Button);self.mainLayout.addWidget(box4)
        self.mainLayout.addWidget(self._create_placement_box())
        self.loadSoftTissueButton=qt.QPushButton("Download/Load Soft Tissue Lmks");box6=self._create_collapsible_box("Step 6 (Optional): Load Ground Truth");box6.layout().addRow(self.loadSoftTissueButton);self.mainLayout.addWidget(box6)
        self.mainLayout.addWidget(self._create_validation_box())
        self.mainLayout.addWidget(self._create_management_box())
        self.mainLayout.addStretch(1)

    def _create_placement_box(self):
        box=self._create_collapsible_box("Step 5: Create Eyeball Placement Run");layout=box.layout()
        self.modelSelector=qt.QComboBox();self.modelSelector.addItems(list(self.model_urls.keys()));layout.addRow("Select Eyeball Model:",self.modelSelector)
        self.siMethodSelector=qt.QComboBox();self.siMethodSelector.addItems(["Guyomarc'h et al. 2012","Kazuta et al. 2022"]);layout.addRow("Superoinferior Method:",self.siMethodSelector)
        self.mlMethodSelector=qt.QComboBox();self.mlMethodSelector.addItems(["Guyomarc'h et al. 2012"]);layout.addRow("Mediolateral Method:",self.mlMethodSelector)
        self.apMethodSelector=qt.QComboBox();self.apMethodSelector.addItems(["Guyomarc'h et al. 2012","Kazuta et al. 2022","Mautner and Wilkinson 2003"]);layout.addRow("Anteroposterior Method:",self.apMethodSelector)
        self.mautnerInstructions = qt.QLabel(
            "<b>Action Required for M&W:</b><br>"
            "1. Draw closed curves 'L_orbit' and 'R_orbit'.<br>"
            "2. Click 'Create M&W Tangent Lines' to draw the tangents."
        );self.mautnerInstructions.setStyleSheet("color:#D4A017;font-weight:bold;");self.mautnerInstructions.setWordWrap(True);self.mautnerInstructions.setVisible(False);layout.addRow(self.mautnerInstructions)
        self.createTangentsButton = qt.QPushButton("Create M&W Tangent Lines")
        self.createTangentsButton.setVisible(False)
        layout.addRow(self.createTangentsButton)
        self.runPlacementButton=qt.QPushButton("Run");layout.addRow(self.runPlacementButton)
        self.placementStatusLabel=qt.QLabel("Ready.");layout.addRow("Status:",self.placementStatusLabel)
        return box

    def _create_validation_box(self):
        box=self._create_collapsible_box("Step 7 (Optional): Run Validation");layout=box.layout()
        self.refreshValidationButton = qt.QPushButton("1. Refresh Validation Status"); layout.addRow(self.refreshValidationButton)
        self.runSelector=qt.QComboBox();layout.addRow("2. Select Run to Validate:",self.runSelector)
        self.runValidationButton=qt.QPushButton("3. Run Validation");layout.addRow(self.runValidationButton)
        notice=qt.QLabel("<i>To compare different runs, copy the results to a spreadsheet before running a new validation.</i>");notice.setWordWrap(True);notice.setStyleSheet("font-style:italic;");layout.addRow(notice)
        self.validationResultsTable=qt.QTableWidget();self.validationResultsTable.setColumnCount(3);self.validationResultsTable.setHorizontalHeaderLabels(["Measurement","Value (mm)","Method"]);self.validationResultsTable.setMinimumHeight(200);self.validationResultsTable.setEditTriggers(qt.QAbstractItemView.NoEditTriggers);self.validationResultsTable.setSelectionBehavior(qt.QAbstractItemView.SelectRows);layout.addRow(self.validationResultsTable)
        self.copyTableButton=qt.QPushButton("Copy Table to Clipboard");layout.addRow(self.copyTableButton)
        return box
        
    def _create_management_box(self):
        box=self._create_collapsible_box("Management");layout=box.layout()
        self.cleanupRunsButton=qt.QPushButton("Clean Up ONLY Runs");layout.addRow(self.cleanupRunsButton)
        self.cleanupAllButton=qt.QPushButton("Clean Up ALL Generated Nodes");layout.addRow(self.cleanupAllButton)
        return box

    def _setup_connections(self):
        self.loadHardTissueButton.connect('clicked(bool)',lambda:self.onLoadMarkups(self.hard_tissue_url,"Guyomarch_hard_tissue"))
        self.loadSoftTissueButton.connect('clicked(bool)',lambda:self.onLoadMarkups(self.soft_tissue_url,"Guyomarch_soft_tissue"))
        self.runStep1Button.connect('clicked(bool)',lambda:self.logic.run_script_with_error_handling(self.logic._execute_script1))
        self.runStep2Button.connect('clicked(bool)',lambda:self.logic.run_script_with_error_handling(self.logic._execute_script2))
        self.createTangentsButton.connect('clicked(bool)', self.onCreateTangents)
        self.runPlacementButton.connect('clicked(bool)',self.onRunPlacement)
        self.apMethodSelector.connect("currentIndexChanged(int)",self.onAPMethodChanged)
        self.runValidationButton.connect('clicked(bool)',self.onRunValidation)
        self.copyTableButton.connect('clicked(bool)',self.onCopyToClipboard)
        self.cleanupRunsButton.connect('clicked(bool)',self.onCleanupRuns)
        self.cleanupAllButton.connect('clicked(bool)',self.onCleanupAll)
        self.refreshValidationButton.connect('clicked(bool)', self.onRefreshValidation)

    def onAPMethodChanged(self, caller=None, event=None, eventData=None):
        isMautner = self.apMethodSelector.currentText == "Mautner and Wilkinson 2003"
        self.mautnerInstructions.setVisible(isMautner)
        self.createTangentsButton.setVisible(isMautner)

        l_orbit = slicer.util.getFirstNodeByName("L_orbit")
        r_orbit = slicer.util.getFirstNodeByName("R_orbit")
        l_tangent = slicer.util.getFirstNodeByName("L_tangent")
        r_tangent = slicer.util.getFirstNodeByName("R_tangent")

        self.createTangentsButton.enabled = isMautner and bool(l_orbit and r_orbit)
        self.createTangentsButton.toolTip = (
            "Ready." if self.createTangentsButton.enabled
            else "Draw 'L_orbit' and 'R_orbit' closed curves first."
        )

        if isMautner:
            self.runPlacementButton.enabled = bool(l_tangent and r_tangent)
            self.runPlacementButton.toolTip = (
                "Ready to run." if self.runPlacementButton.enabled
                else "Click 'Create M&W Tangent Lines' first."
            )
        else:
            self.runPlacementButton.enabled = True
            self.runPlacementButton.toolTip = "Ready to run."
    
    def onRefreshValidation(self, silent=False):
        shNode = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        current_selection = self.runSelector.currentText
        self.runSelector.blockSignals(True)
        self.runSelector.clear()
        
        sceneItemID = shNode.GetSceneItemID()
        childIDs = vtk.vtkIdList()
        shNode.GetItemChildren(sceneItemID, childIDs)
        
        run_numbers = set()
        for i in range(childIDs.GetNumberOfIds()):
            itemID = childIDs.GetId(i)
            itemName = shNode.GetItemName(itemID)
            isFolder = shNode.GetItemDataNode(itemID) is None
            if isFolder and itemName.startswith("Run"):
                match = re.search(r"Run(\d+)", itemName)
                if match: run_numbers.add(match.group(1))

        sorted_runs = sorted(list(run_numbers), key=int)
        if sorted_runs:
            self.runSelector.addItems(sorted_runs)
            if current_selection in sorted_runs:
                self.runSelector.setCurrentText(current_selection)
        
        self.runSelector.blockSignals(False)

        run_id = self.runSelector.currentText
        self.runValidationButton.enabled = False
        
        truth_node_exists = slicer.util.getFirstNodeByName("Guyomarch_soft_tissue") is not None
        run_id_exists = run_id != ""

        has_left_folder = False
        has_right_folder = False
        if run_id_exists:
            for i in range(childIDs.GetNumberOfIds()):
                itemID = childIDs.GetId(i)
                itemName = shNode.GetItemName(itemID)
                isFolder = shNode.GetItemDataNode(itemID) is None
                if isFolder:
                    if itemName.startswith(f"Run{run_id}") and "Left" in itemName: has_left_folder = True
                    if itemName.startswith(f"Run{run_id}") and "Right" in itemName: has_right_folder = True
        
        all_conditions_met = truth_node_exists and run_id_exists and has_left_folder and has_right_folder
        self.runValidationButton.enabled = all_conditions_met

        if not truth_node_exists:
            self.runValidationButton.toolTip = "Validation requires 'Guyomarch_soft_tissue' node (Step 6)."
        elif not run_id_exists:
            self.runValidationButton.toolTip = "No Runs found. Click 'Refresh' after creating a run."
        elif not (has_left_folder and has_right_folder):
            self.runValidationButton.toolTip = f"Run {run_id} is missing a complete Left/Right folder pair."
        else:
            self.runValidationButton.toolTip = "Ready to validate."

        if not silent: slicer.util.infoDisplay("Validation status refreshed.")
    
    def _create_collapsible_box(self,title):
        try:
            import ctk
            box = ctk.ctkCollapsibleButton()
        except ImportError:
            box = qt.QGroupBox()
            box.setCheckable(True)
        box.text = title
        layout = qt.QFormLayout(box)
        return box

    def onRunPlacement(self):
        currentSettings = {
            "model": self.modelSelector.currentText.split(" ")[0],
            "si": self.siMethodSelector.currentText,
            "ml": self.mlMethodSelector.currentText,
            "ap": self.apMethodSelector.currentText
        }
        
        if not hasattr(self, 'lastRunSettings') or self.lastRunSettings != currentSettings:
            if hasattr(self, 'lastRunSettings'): self.runCounter += 1
            self.lastRunSettings = currentSettings

        self.logic.run_script_with_error_handling(self.logic._execute_script3,self.runCounter,self.modelSelector.currentText,self.model_urls,self.placementStatusLabel,self.siMethodSelector.currentText,self.mlMethodSelector.currentText,self.apMethodSelector.currentText)
    
    def onLoadMarkups(self,url,node_name):
        if slicer.util.getFirstNodeByName(node_name):slicer.util.infoDisplay(f"Node '{node_name}' already exists.");return
        try:
            temp_path=os.path.join(slicer.app.temporaryPath,os.path.basename(url.split('?')[0]));urllib.request.urlretrieve(url,temp_path)
            node=slicer.util.loadMarkups(temp_path);node.SetName(node_name)
            slicer.util.infoDisplay(f"Successfully loaded '{node_name}'.")
        except Exception as e:slicer.util.errorDisplay(f"Failed to load from URL: {e}");slicer.util.showStatusMessage("")

    def onCreateTangents(self):
        ok = self.logic.run_script_with_error_handling(self.logic._execute_create_tangents)
        if ok:
            slicer.util.infoDisplay("L_tangent and R_tangent created.")
            self.onAPMethodChanged()

    def onRunValidation(self):
        run_id=self.runSelector.currentText
        if not run_id:slicer.util.warningDisplay("Please select a run to validate.");return
        results=self.logic.run_script_with_error_handling(self.logic._execute_script4,run_id)
        if not results:return
        self.validationResultsTable.setRowCount(0);self.validationResultsTable.setRowCount(len(results))
        for i,row_data in enumerate(results):
            measurement,value,method=row_data;self.validationResultsTable.setItem(i,0,qt.QTableWidgetItem(measurement));self.validationResultsTable.setItem(i,1,qt.QTableWidgetItem(str(value)));self.validationResultsTable.setItem(i,2,qt.QTableWidgetItem(method))
        self.validationResultsTable.resizeColumnsToContents()

    def onCopyToClipboard(self):
        clipboard=qt.QApplication.clipboard();text=""
        headers=[self.validationResultsTable.horizontalHeaderItem(c).text() for c in range(self.validationResultsTable.columnCount)];text+="\t".join(headers)+"\n"
        for r in range(self.validationResultsTable.rowCount):
            row_items=[self.validationResultsTable.item(r,c).text() if self.validationResultsTable.item(r,c) else "" for c in range(self.validationResultsTable.columnCount)]
            text+="\t".join(row_items)+"\n"
        clipboard.setText(text);slicer.util.infoDisplay("Results table copied to clipboard.")

    def onCleanupRuns(self):
        self.logic.undo_runs();self.placementStatusLabel.text="Ready.";slicer.util.infoDisplay("Run cleanup complete.")
        
    def onCleanupAll(self):
        self.logic.undo_all();self.placementStatusLabel.text="Ready.";slicer.util.infoDisplay("Full cleanup complete.")

# --- Main execution block ---
try:
    if 'advancedWorkflowGUI' in globals() and advancedWorkflowGUI.parent():globals()['advancedWorkflowGUI'].parent().close()
    del globals()['advancedWorkflowGUI']
except(NameError,KeyError):pass
advancedWorkflowGUI=AdvancedOrbitalWorkflowGUI()
dockWidget=qt.QDockWidget("Advanced Orbital Workflow");dockWidget.setWidget(advancedWorkflowGUI)
slicer.util.mainWindow().addDockWidget(qt.Qt.RightDockWidgetArea,dockWidget);dockWidget.show()