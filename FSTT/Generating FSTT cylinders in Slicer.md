# Interactive Facial Soft Tissue Thickness Generation Tool

> [!IMPORTANT]
> YOU MUST HAVE THE SLICERMORPH EXTENSION INSTALLED IN YOUR 3D SLICER

## Contents

The code below opens a Graphic User Interface in 3D Slicer[^1] guiding through the process of landmark placement and the virtual FSTT cylinder creation. 
<details>
    
<summary> Full GUI for FSTT </summary>


```python
# Interactive Facial Soft Tissue Thickness Generation Tool
#
# Requires: SlicerMorph extension in 3D Slicer.
#
# Geometry reference (perpendicular to bone surface):
#   Cavanagh & Steyn (2011), Fig. 26 — tissue thickness measured along the
#   perpendicular to the tangent plane at the bony landmark. In 3D, the
#   perpendicular is the face normal of the closest surface triangle (model
#   mode) or the isosurface gradient at the bone boundary (volume mode).

import os
import vtk
import numpy as np
import qt
import slicer
import json


class SoftTissueThicknessPegsGUI(qt.QWidget):

    # ----- Logical step identifiers (independent of stack indices) -----
    STEP_WELCOME        = "welcome"
    STEP_FHP            = "fhp"
    STEP_CROP           = "crop"
    STEP_SEGMENTATION   = "segmentation"
    STEP_LOAD_SURFACE   = "load_surface"
    STEP_LOAD_LANDMARKS = "load_landmarks"
    STEP_HELPERS        = "helpers"
    STEP_GENERATE       = "generate"
    STEP_ADJUST         = "adjust"
    STEP_REFINE         = "refine"
    STEP_EXPORT         = "export"

    def __init__(self, parent=None):
        qt.QWidget.__init__(self, parent)
        self.setWindowTitle("Soft Tissue Thickness Cylinders Tool")
        self.setObjectName("SoftTissueThicknessPegsGUI")
        self.setWindowFlags(
            self.windowFlags() | qt.Qt.WindowStaysOnTopHint | qt.Qt.Window
        )

        self.mainLayout = qt.QVBoxLayout(self)
        self.mainLayout.setSpacing(10)

        self.stepStack = qt.QStackedWidget()
        self.mainLayout.addWidget(self.stepStack)

        # ----- Node storage -----
        self.landmarksNode = None
        self.surfaceModel = None
        self.volumeNode = None
        self.useVolumeMode = False
        self.pegModels = {}          # {label: modelNode}       — mean cylinders
        self.pegLines = {}           # {label: lineNode}        — mean lines
        self.pegLengthData = {}      # {label: float}
        self.sdPegModels = {}        # {'-SD': {label: model}, '+SD': {...}}
        self.sdPegLines = {}         # {'-SD': {label: line},  '+SD': {...}}

        # Construction helpers
        self.constructionLines = {}
        self.orbitCurves = {}

        # Realignment / segmentation
        self.needsRealignment = False
        self.needsSegmentation = False
        self.croppedVolume = None
        self.boneSegmentationNode = None
        self.fhpTransformNode = None

        # Workflow tracking
        self.stepIndexById = {}   # stepId -> stack index
        self.workflow = []        # ordered list of stepIds for the current run
        self.workflowPos = 0

        # ---- Normal-disambiguation toggles ----
        # Model mode: use PCA reference to fix inward normals (recommended).
        # Verified against diagnostic on 38 landmarks: fixes goL, leaves
        # all 37 correct normal directions untouched.
        self.use_pca_sign_model  = True
        # Volume mode: same fix, but costs ~10x more per landmark (voxel scan
        # over a 4 mm ball).  Enable only if volume-mode flips are observed.
        self.use_pca_sign_volume = False
        # Last run's flips, for the status line and future debugging.
        self.last_pca_flips = []

        # Per-peg refinement state (populated after generation / refresh)
        self.pegBias = {}         # {label: 0..100}
        self.pegManualDir = {}    # {label: np.array or None}  manual target direction
        self.pegRefined = set()   # {label} — user-touched, do not overwrite on global reapply
        self.refineRows = {}      # {label: {widgets...}} for fast refresh

        # Default FSTT means and SDs (mm) — Hona & Stephan 2024
        self.defaultFSTT = {
            "op": {"mean": 6.0, "sd": 2.0}, "v": {"mean": 5.0, "sd": 1.5},
            "g": {"mean": 5.5, "sd": 1.0}, "n": {"mean": 6.0, "sd": 1.5},
            "mn": {"mean": 4.5, "sd": 1.5}, "me": {"mean": 7.0, "sd": 2.5},
            "rhi": {"mean": 3.0, "sd": 1.0}, "ss": {"mean": 13.5, "sd": 3.5},
            "mp": {"mean": 11.5, "sd": 2.5}, "pr": {"mean": 12.0, "sd": 3.0},
            "id": {"mean": 13.5, "sd": 3.0}, "sm": {"mean": 11.0, "sd": 2.0},
            "pg": {"mean": 11.0, "sd": 2.5}, "gn": {"mean": 7.5, "sd": 2.5},
            "msoL": {"mean": 7.0, "sd": 2.0}, "msoR": {"mean": 7.0, "sd": 2.0},
            "mioL": {"mean": 6.5, "sd": 3.0}, "mioR": {"mean": 6.5, "sd": 3.0},
            "acL": {"mean": 10.0, "sd": 3.0}, "acR": {"mean": 10.0, "sd": 3.0},
            "goL": {"mean": 12.5, "sd": 6.0}, "goR": {"mean": 12.5, "sd": 6.0},
            "zyL": {"mean": 7.5, "sd": 3.0}, "zyR": {"mean": 7.5, "sd": 3.0},
            "sCL": {"mean": 10.5, "sd": 2.5}, "sCR": {"mean": 10.5, "sd": 2.5},
            "iCL": {"mean": 11.0, "sd": 2.5}, "iCR": {"mean": 11.0, "sd": 2.5},
            "ecm2(s)L": {"mean": 26.0, "sd": 7.0}, "ecm2(s)R": {"mean": 26.0, "sd": 7.0},
            "ecm2(i)L": {"mean": 22.0, "sd": 6.5}, "ecm2(i)R": {"mean": 22.0, "sd": 6.5},
            "mrL": {"mean": 19.5, "sd": 5.0}, "mrR": {"mean": 19.5, "sd": 5.0},
            "mmbL": {"mean": 11.0, "sd": 4.0}, "mmbR": {"mean": 11.0, "sd": 4.0},
        }

        self.createAllStepWidgets()
        self.setupNavigation()
        self._connect_subject_hierarchy_jump()
        self.syncWithScene()
        self._buildWorkflow()
        self.updateStepUI()

    # ================================================================
    # WORKFLOW / NAVIGATION
    # ================================================================

    def createAllStepWidgets(self):
        self._addStep(self.STEP_WELCOME,        self.createStep0_Welcome())
        self._addStep(self.STEP_FHP,            self.createStep0_5_FHPRealignment())
        self._addStep(self.STEP_CROP,           self.createStep0_75_ROICrop())
        self._addStep(self.STEP_SEGMENTATION,   self.createStep1_5_BoneSegmentation())
        self._addStep(self.STEP_LOAD_SURFACE,   self.createStep2_LoadSurface())
        self._addStep(self.STEP_LOAD_LANDMARKS, self.createStep3_LoadLandmarks())
        self._addStep(self.STEP_HELPERS,        self.createStep3_5_LandmarkHelpers())
        self._addStep(self.STEP_GENERATE,       self.createStep4_GeneratePegs())
        self._addStep(self.STEP_ADJUST,         self.createStep5_AdjustPegs())
        self._addStep(self.STEP_REFINE,         self.createStep5_5_RefinePegs())
        self._addStep(self.STEP_EXPORT,         self.createStep6_Export())

    def _addStep(self, stepId, widget):
        self.stepStack.addWidget(widget)
        self.stepIndexById[stepId] = self.stepStack.indexOf(widget)

    def _buildWorkflow(self):
        wf = [self.STEP_WELCOME]
        if getattr(self, "needRealignmentCheckbox", None) and \
                self.needRealignmentCheckbox.isChecked():
            wf.append(self.STEP_FHP)
        wf.append(self.STEP_CROP)
        if getattr(self, "needSegmentationCheckbox", None) and \
                self.needSegmentationCheckbox.isChecked():
            wf.append(self.STEP_SEGMENTATION)
        wf.extend([
            self.STEP_LOAD_SURFACE, self.STEP_LOAD_LANDMARKS,
            self.STEP_HELPERS, self.STEP_GENERATE,
            self.STEP_ADJUST, self.STEP_REFINE, self.STEP_EXPORT,
        ])
        self.workflow = wf
        # Reset position if out of range
        self.workflowPos = min(self.workflowPos, len(wf) - 1)

    def _onWelcomeOptionChanged(self):
        """Rebuild the workflow when the user toggles a Welcome checkbox,
        but only if we're currently sitting on the Welcome step."""
        if self.workflow and self.workflowPos == 0:
            self._buildWorkflow()
            self.updateStepUI()

    def setupNavigation(self):
        navWidget = qt.QWidget()
        navLayout = qt.QHBoxLayout(navWidget)
        navLayout.setContentsMargins(0, 0, 0, 0)

        self.prevButton = qt.QPushButton("Previous")
        self.prevButton.clicked.connect(self.onPrevButtonClicked)

        self.stepLabel = qt.QLabel("Step 1/1")
        self.stepLabel.setAlignment(qt.Qt.AlignCenter)
        self.stepLabel.setStyleSheet("font-weight: bold; font-size: 14px;")

        self.nextButton = qt.QPushButton("Next")
        self.nextButton.clicked.connect(self.onNextButtonClicked)

        navLayout.addWidget(self.prevButton)
        navLayout.addStretch(1)
        navLayout.addWidget(self.stepLabel)
        navLayout.addStretch(1)
        navLayout.addWidget(self.nextButton)

        self.mainLayout.addWidget(navWidget)

    def _syncSelectorsFromCache(self):
        """Push cached node references into the comboboxes if they aren't set yet,
        so the UI reflects state regardless of signal ordering."""
        try:
            if self.surfaceModel and not self.surfaceModelSelector.currentNode():
                self.surfaceModelSelector.setCurrentNode(self.surfaceModel)
        except Exception:
            pass
        try:
            if self.volumeNode and not self.volumeSelector.currentNode():
                self.volumeSelector.setCurrentNode(self.volumeNode)
        except Exception:
            pass
        try:
            if self.landmarksNode and not self.landmarksSelector.currentNode():
                self.landmarksSelector.setCurrentNode(self.landmarksNode)
        except Exception:
            pass

    def updateStepUI(self):
        if not self.workflow:
            return
        currentId = self.workflow[self.workflowPos]
        self.stepStack.setCurrentIndex(self.stepIndexById[currentId])
        self.stepLabel.setText(f"Step {self.workflowPos + 1}/{len(self.workflow)}")
        self.prevButton.setEnabled(self.workflowPos > 0)
        self.nextButton.setEnabled(self.workflowPos < len(self.workflow) - 1)

        self._syncSelectorsFromCache()

        self._updateStepGate(currentId)

        # Detach the drag observer whenever we're NOT on the Refine step
        if currentId != self.STEP_REFINE:
            self._detach_refine_drag_observer()

        if currentId == self.STEP_ADJUST:
            self._refreshAdjustmentPanel()
        elif currentId == self.STEP_REFINE:
            self._onEnterRefineStep()

    def _updateStepGate(self, stepId):
        # Pull current combobox state into caches first so the gates see it
        if stepId == self.STEP_LOAD_SURFACE:
            if self.useVolumeMode:
                cb_vol = self.volumeSelector.currentNode()
                if cb_vol:
                    self.volumeNode = cb_vol
            else:
                cb_model = self.surfaceModelSelector.currentNode()
                if cb_model:
                    self.surfaceModel = cb_model

            ready = bool(self.surfaceModel) or bool(self.volumeNode)
            self.nextButton.setEnabled(ready)
            if not ready:
                self.step2StatusLabel.setText(
                    "Status: ⚠️ Select a surface model or CT volume to continue."
                )
            return

        if stepId == self.STEP_LOAD_LANDMARKS:
            cb_lm = self.landmarksSelector.currentNode()
            if cb_lm:
                self.landmarksNode = cb_lm
            ready = self.landmarksNode is not None
            self.nextButton.setEnabled(ready)
            return

        if stepId == self.STEP_GENERATE:
            self.nextButton.setEnabled(bool(self.pegModels))
            return

        self.nextButton.setEnabled(self.workflowPos < len(self.workflow) - 1)    

    def _validateStep(self, stepId):
        if stepId == self.STEP_LOAD_SURFACE:
            if not self.surfaceModel and not self.volumeNode:
                slicer.util.warningDisplay("Please select a surface model or CT volume first.")
                return False
        elif stepId == self.STEP_LOAD_LANDMARKS:
            if not self.landmarksNode:
                slicer.util.warningDisplay("Please load landmarks before continuing.")
                return False
        elif stepId == self.STEP_GENERATE:
            if not self.pegModels:
                slicer.util.warningDisplay("Please click 'Generate Cylinders' before continuing.")
                return False
        return True

    def _refreshGate(self):
        if self.workflow:
            self._updateStepGate(self.workflow[self.workflowPos])

    def onNextButtonClicked(self):
        if not self.workflow:
            return
        currentId = self.workflow[self.workflowPos]
        print(f"[NAV] Next clicked on {currentId} (pos {self.workflowPos}/{len(self.workflow)-1})")

        if currentId == self.STEP_WELCOME:
            self._buildWorkflow()
            self.workflowPos = min(1, len(self.workflow) - 1)
            self.updateStepUI()
            print(f"[NAV] After Welcome → pos {self.workflowPos} ({self.workflow[self.workflowPos]})")
            return

        if not self._validateStep(currentId):
            print(f"[NAV] Validation failed for {currentId}")
            return

        if self.workflowPos < len(self.workflow) - 1:
            self.workflowPos += 1
            self.updateStepUI()
            print(f"[NAV] Advanced to pos {self.workflowPos} ({self.workflow[self.workflowPos]})")
        else:
            print(f"[NAV] Already at last step")

    def onPrevButtonClicked(self):
        if self.workflowPos > 0:
            self.workflowPos -= 1
            self.updateStepUI()

    # ================================================================
    # STEP 0 — WELCOME
    # ================================================================
    def createStep0_Welcome(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Welcome to the Soft Tissue Thickness Cylinders Tool")
        title.setStyleSheet("font-weight: bold; font-size: 18px;")
        title.setAlignment(qt.Qt.AlignCenter)
        layout.addWidget(title)

        desc = qt.QLabel(
            "This tool helps you create facial soft tissue thickness (FSTT) predictions "
            "for craniofacial approximation.\n\n"
            "Choose which optional preprocessing steps you need below — the workflow "
            "will only include the steps you select."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        optionsGroup = qt.QGroupBox("Workflow Setup")
        optionsLayout = qt.QVBoxLayout(optionsGroup)

        self.needRealignmentCheckbox = qt.QCheckBox(
            "🔄 My volume needs FHP realignment"
        )
        self.needRealignmentCheckbox.setToolTip(
            "Adds a step to re-orient the volume to the Frankfort Horizontal Plane."
        )
        self.needRealignmentCheckbox.setChecked(False)
        self.needRealignmentCheckbox.toggled.connect(self._onWelcomeOptionChanged)
        optionsLayout.addWidget(self.needRealignmentCheckbox)

        self.needSegmentationCheckbox = qt.QCheckBox(
            "🦴 I need to create bone segmentation"
        )
        self.needSegmentationCheckbox.setToolTip(
            "Adds automatic threshold-based bone segmentation."
        )
        self.needSegmentationCheckbox.setChecked(False)
        self.needSegmentationCheckbox.toggled.connect(self._onWelcomeOptionChanged)
        optionsLayout.addWidget(self.needSegmentationCheckbox)

        layout.addWidget(optionsGroup)
   

        infoLabel = qt.QLabel(
            "<b>ℹ️ Workflow will include:</b><br>"
            "✓ Load or create your 3D skull model<br>"
            "✓ Load hard tissue landmarks<br>"
            "✓ Use helpers to place Type II/III landmarks<br>"
            "✓ Generate FSTT cylinders automatically<br>"
            "✓ Adjust and export your results"
        )
        infoLabel.setTextFormat(qt.Qt.RichText)
        infoLabel.setWordWrap(True)
        infoLabel.setStyleSheet(
            "background-color: #E3F2FD; border: 1px solid #2196F3; "
            "border-radius: 5px; padding: 10px;"
        )
        layout.addWidget(infoLabel)

        self.step0StatusLabel = qt.QLabel(
            "Status: Check the options above, then click 'Next' to begin."
        )
        self.step0StatusLabel.setWordWrap(True)
        layout.addWidget(self.step0StatusLabel)

        layout.addStretch(1)
        return widget

    # ================================================================
    # STEP — FHP REALIGNMENT
    # ================================================================

    def createStep0_5_FHPRealignment(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step: FHP Realignment")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Realign your volume to the Frankfort Horizontal Plane for consistent orientation.\n"
            "FHP is defined by left porion (poL), right porion (poR), and left orbitale (zyoL/orbL)."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        volumeGroup = qt.QGroupBox("1. Select Volume")
        volumeLayout = qt.QFormLayout(volumeGroup)
        self.fhpVolumeSelector = slicer.qMRMLNodeComboBox()
        self.fhpVolumeSelector.nodeTypes = ["vtkMRMLScalarVolumeNode"]
        self.fhpVolumeSelector.setMRMLScene(slicer.mrmlScene)
        self.fhpVolumeSelector.addEnabled = False
        self.fhpVolumeSelector.removeEnabled = False
        self.fhpVolumeSelector.noneEnabled = False
        self.fhpVolumeSelector.currentNodeChanged.connect(self.onFHPVolumeSelected)
        volumeLayout.addRow("CT Volume:", self.fhpVolumeSelector)
        layout.addWidget(volumeGroup)

        landmarkGroup = qt.QGroupBox("2. Select or Load FHP Landmarks")
        landmarkLayout = qt.QVBoxLayout(landmarkGroup)
        formLayout = qt.QFormLayout()
        self.fhpLandmarksSelector = slicer.qMRMLNodeComboBox()
        self.fhpLandmarksSelector.nodeTypes = ["vtkMRMLMarkupsFiducialNode"]
        self.fhpLandmarksSelector.setMRMLScene(slicer.mrmlScene)
        self.fhpLandmarksSelector.addEnabled = False
        self.fhpLandmarksSelector.removeEnabled = False
        self.fhpLandmarksSelector.noneEnabled = True
        self.fhpLandmarksSelector.currentNodeChanged.connect(self.onFHPLandmarksSelected)
        formLayout.addRow("FHP Landmarks:", self.fhpLandmarksSelector)
        landmarkLayout.addLayout(formLayout)

        self.autoLoadFHPButton = qt.QPushButton("📥 Download FHP Landmark Template")
        self.autoLoadFHPButton.clicked.connect(self.autoLoadFHPLandmarks)
        landmarkLayout.addWidget(self.autoLoadFHPButton)
        layout.addWidget(landmarkGroup)

        applyGroup = qt.QGroupBox("3. Apply Realignment")
        applyLayout = qt.QVBoxLayout(applyGroup)
        self.applyFHPButton = qt.QPushButton("🔄 Apply FHP Realignment")
        self.applyFHPButton.setStyleSheet(
            "background-color: #2196F3; color: white; font-weight: bold; padding: 8px;"
        )
        self.applyFHPButton.setEnabled(False)
        self.applyFHPButton.clicked.connect(self.onApplyFHP)
        applyLayout.addWidget(self.applyFHPButton)

        self.undoFHPButton = qt.QPushButton("↩️ Undo Realignment")
        self.undoFHPButton.setEnabled(False)
        self.undoFHPButton.clicked.connect(self.onUndoFHP)
        applyLayout.addWidget(self.undoFHPButton)
        layout.addWidget(applyGroup)

        self.stepFHPStatusLabel = qt.QLabel(
            "Status: Select a volume and load FHP landmarks."
        )
        self.stepFHPStatusLabel.setWordWrap(True)
        layout.addWidget(self.stepFHPStatusLabel)

        layout.addStretch(1)
        return widget

    def _normalize_landmark_label(self, label):
        return ''.join(c for c in label.lower() if c.isalpha())

    def _match_fhp_landmarks(self, node):
        """Return (has_poL, has_poR, has_zyoL)."""
        if node is None:
            return False, False, False
        labels = [
            self._normalize_landmark_label(node.GetNthControlPointLabel(i))
            for i in range(node.GetNumberOfControlPoints())
        ]
        has_poL = any(s in ("pol", "porionl", "porionleft") for s in labels) or \
                  any("porionl" in s or ("po" in s and "l" in s and "r" not in s)
                      for s in labels)
        has_poR = any(s in ("por", "porionr", "porionright") for s in labels) or \
                  any("porionr" in s or ("po" in s and "r" in s and "l" not in s)
                      for s in labels)
        has_zyoL = any(("zyo" in s or "orb" in s or "orbitale" in s) and "l" in s
                       for s in labels)
        return has_poL, has_poR, has_zyoL

    def onFHPVolumeSelected(self, node):
        if node:
            self.volumeNode = node
            self.stepFHPStatusLabel.setText(
                f"Status: Volume '{node.GetName()}' selected."
            )
        else:
            self.volumeNode = None
        self.onFHPLandmarksSelected(self.fhpLandmarksSelector.currentNode())

    def onFHPLandmarksSelected(self, node):
        if not node or not self.volumeNode:
            self.applyFHPButton.setEnabled(False)
            return
        has_poL, has_poR, has_zyoL = self._match_fhp_landmarks(node)
        if has_poL and has_poR and has_zyoL:
            self.applyFHPButton.setEnabled(True)
            self.stepFHPStatusLabel.setText(
                "Status: ✅ All FHP landmarks found. Ready to apply realignment."
            )
        else:
            self.applyFHPButton.setEnabled(False)
            missing = []
            if not has_poL: missing.append("poL")
            if not has_poR: missing.append("poR")
            if not has_zyoL: missing.append("zyoL/orbL")
            self.stepFHPStatusLabel.setText(
                f"Status: Missing landmarks: {', '.join(missing)}"
            )

    def onApplyFHP(self):
        inputVolume = self.fhpVolumeSelector.currentNode() or \
                      self.volumeNode or self.croppedVolume
        if not inputVolume:
            slicer.util.errorDisplay("Please select a CT volume.")
            return
        self.volumeNode = inputVolume

        fhpNode = self.fhpLandmarksSelector.currentNode()
        if not fhpNode:
            slicer.util.errorDisplay("Please load or select FHP landmarks.")
            return

        has_poL, has_poR, has_zyoL = self._match_fhp_landmarks(fhpNode)
        if not (has_poL and has_poR and has_zyoL):
            slicer.util.errorDisplay(
                "FHP landmarks incomplete. Need poL, poR, and zyoL/orbL."
            )
            return

        # Remove any previous transform to avoid stacking
        if self.fhpTransformNode:
            slicer.mrmlScene.RemoveNode(self.fhpTransformNode)
            self.fhpTransformNode = None

        self.stepFHPStatusLabel.setText("Status: Applying FHP realignment...")
        slicer.app.processEvents()

        try:
            poL_pos = poR_pos = zyoL_pos = None
            for i in range(fhpNode.GetNumberOfControlPoints()):
                raw = fhpNode.GetNthControlPointLabel(i)
                norm = self._normalize_landmark_label(raw)
                pos = np.zeros(3)
                fhpNode.GetNthControlPointPositionWorld(i, pos)
                if ("pol" in norm or "porionl" in norm) and poL_pos is None:
                    poL_pos = np.array(pos)
                elif ("por" in norm or "porionr" in norm) and poR_pos is None:
                    poR_pos = np.array(pos)
                elif ("zyo" in norm or "orb" in norm or "orbitale" in norm) and zyoL_pos is None:
                    zyoL_pos = np.array(pos)

            if poL_pos is None or poR_pos is None or zyoL_pos is None:
                raise ValueError("Could not find all FHP landmarks.")

            # --- Build the three-stage rotation (identical math to original) ---
            po_vec = poR_pos - poL_pos
            t1 = vtk.vtkTransform()
            t1.RotateZ(-np.arctan2(po_vec[1], po_vec[0]) * 180 / np.pi)

            zyoL_p1 = np.array(t1.GetMatrix().MultiplyPoint(np.append(zyoL_pos, 1.0)))[:3]
            poR_p1 = np.array(t1.GetMatrix().MultiplyPoint(np.append(poR_pos, 1.0)))[:3]
            poL_p1 = np.array(t1.GetMatrix().MultiplyPoint(np.append(poL_pos, 1.0)))[:3]

            po_vec_p1 = poR_p1 - poL_p1
            t2 = vtk.vtkTransform()
            t2.RotateY(np.arctan2(po_vec_p1[2], po_vec_p1[0]) * 180 / np.pi)

            zyoL_p2 = np.array(t2.GetMatrix().MultiplyPoint(np.append(zyoL_p1, 1.0)))[:3]
            poR_p2 = np.array(t2.GetMatrix().MultiplyPoint(np.append(poR_p1, 1.0)))[:3]
            poL_p2 = np.array(t2.GetMatrix().MultiplyPoint(np.append(poL_p1, 1.0)))[:3]

            mid_porion_p2 = (poR_p2 + poL_p2) / 2.0
            po_zyo_vec = zyoL_p2 - mid_porion_p2
            t3 = vtk.vtkTransform()
            t3.RotateX(-np.arctan2(po_zyo_vec[2], po_zyo_vec[1]) * 180 / np.pi)

            final = vtk.vtkTransform()
            final.Concatenate(t1)
            final.Concatenate(t2)
            final.Concatenate(t3)

            self.fhpTransformNode = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLLinearTransformNode", "FHP_Transform"
            )
            self.fhpTransformNode.SetMatrixTransformToParent(final.GetMatrix())

            inputVolume.SetAndObserveTransformNodeID(self.fhpTransformNode.GetID())
            if self.landmarksNode:
                self.landmarksNode.SetAndObserveTransformNodeID(self.fhpTransformNode.GetID())

            inputVolume.HardenTransform()
            if self.landmarksNode:
                self.landmarksNode.HardenTransform()

            self.undoFHPButton.setEnabled(True)
            self.stepFHPStatusLabel.setText("Status: ✅ FHP realignment applied.")
            slicer.util.showStatusMessage("FHP realignment complete", 3000)
        except Exception as e:
            self.stepFHPStatusLabel.setText(f"Status: ❌ Error: {e}")
            slicer.util.errorDisplay(f"FHP realignment failed:\n{e}")
            import traceback; traceback.print_exc()

    def onUndoFHP(self):
        if not self.volumeNode:
            return
        if self.fhpTransformNode:
            self.volumeNode.SetAndObserveTransformNodeID(None)
            slicer.mrmlScene.RemoveNode(self.fhpTransformNode)
            self.fhpTransformNode = None
        self.undoFHPButton.setEnabled(False)
        self.stepFHPStatusLabel.setText("Status: Realignment undone.")

    def autoLoadFHPLandmarks(self):
        import urllib.request
        url = "https://github.com/user-attachments/files/22434441/FHP_landmarks.json"
        self.stepFHPStatusLabel.setText("Status: Downloading FHP landmarks...")
        slicer.app.processEvents()
        try:
            tmp = os.path.join(slicer.app.temporaryPath, "FHP_landmarks.json")
            urllib.request.urlretrieve(url, tmp)
            loaded = slicer.util.loadMarkups(tmp)
            if loaded:
                loaded.SetName("FHP_Landmarks")
                self.fhpLandmarksSelector.setCurrentNode(loaded)
                self.onFHPLandmarksSelected(loaded)
                self.stepFHPStatusLabel.setText(
                    f"Status: Loaded FHP landmarks ({loaded.GetNumberOfControlPoints()} pts)."
                )
            else:
                raise RuntimeError("Download succeeded but load failed.")
        except Exception as e:
            self.stepFHPStatusLabel.setText(f"Status: Error: {e}")
            slicer.util.errorDisplay(f"Download failed: {e}")

    # ================================================================
    # STEP — ROI CROP
    # ================================================================

    def createStep0_75_ROICrop(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step (Optional): Crop Volume with ROI")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Optionally crop a large volume to the region of interest to speed up "
            "processing. Click 'Next' to skip."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        # --- Volume selector (so this step works without FHP having run) ---
        volGroup = qt.QGroupBox("Volume to Crop")
        volForm = qt.QFormLayout(volGroup)
        self.cropVolumeSelector = slicer.qMRMLNodeComboBox()
        self.cropVolumeSelector.nodeTypes = ["vtkMRMLScalarVolumeNode"]
        self.cropVolumeSelector.setMRMLScene(slicer.mrmlScene)
        self.cropVolumeSelector.addEnabled = False
        self.cropVolumeSelector.removeEnabled = False
        self.cropVolumeSelector.noneEnabled = True
        self.cropVolumeSelector.currentNodeChanged.connect(self._onCropVolumeSelected)
        volForm.addRow("Volume:", self.cropVolumeSelector)
        layout.addWidget(volGroup)

        # Pre-populate from cache (FHP step, syncWithScene, etc.)
        if self.volumeNode:
            self.cropVolumeSelector.setCurrentNode(self.volumeNode)

        vrButton = qt.QPushButton("📦 Open Volume Rendering Module")
        vrButton.clicked.connect(lambda: slicer.util.selectModule("VolumeRendering"))
        layout.addWidget(vrButton)

        roiGroup = qt.QGroupBox("Region of Interest")
        roiForm = qt.QFormLayout(roiGroup)

        createRoiButton = qt.QPushButton("➕ Create New ROI Box")
        createRoiButton.setToolTip(
            "Creates a new ROI markups node. Adjust its bounds in the 3D/slice views, "
            "then click 'Crop Volume'."
        )
        createRoiButton.clicked.connect(self._onCreateROI)
        roiForm.addRow("", createRoiButton)

        self.roiSelector = slicer.qMRMLNodeComboBox()
        self.roiSelector.nodeTypes = ["vtkMRMLAnnotationROINode", "vtkMRMLMarkupsROINode"]
        self.roiSelector.setMRMLScene(slicer.mrmlScene)
        self.roiSelector.addEnabled = False
        self.roiSelector.removeEnabled = False
        self.roiSelector.noneEnabled = True
        roiForm.addRow("ROI:", self.roiSelector)
        layout.addWidget(roiGroup)

        self.cropButton = qt.QPushButton("✂ Crop Volume")
        self.cropButton.setStyleSheet(
            "background-color: #FF9800; color: white; font-weight: bold; padding: 8px;"
        )
        self.cropButton.clicked.connect(self.onCropVolume)
        layout.addWidget(self.cropButton)

        self.stepCropStatusLabel = qt.QLabel(
            "Status: Optional — select a volume and ROI, or click 'Next' to skip."
        )
        self.stepCropStatusLabel.setWordWrap(True)
        layout.addWidget(self.stepCropStatusLabel)

        layout.addStretch(1)
        return widget


    def _onCropVolumeSelected(self, node):
        if node:
            self.volumeNode = node
            self.stepCropStatusLabel.setText(f"Status: Using '{node.GetName()}'.")


    def _onCreateROI(self):
        try:
            roiNode = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLMarkupsROINode", "Crop_ROI"
            )
            # Centre it on the current volume, roughly
            vol = self.cropVolumeSelector.currentNode() or self.volumeNode
            if vol:
                import vtk as _vtk
                bounds = [0.0] * 6
                vol.GetRASBounds(bounds)
                center = [(bounds[i * 2] + bounds[i * 2 + 1]) / 2.0 for i in range(3)]
                radii = [(bounds[i * 2 + 1] - bounds[i * 2]) / 4.0 for i in range(3)]
                roiNode.SetCenter(center)
                roiNode.SetRadiusXYZ(radii)
            self.roiSelector.setCurrentNode(roiNode)
            self.stepCropStatusLabel.setText(
                "Status: ROI created. Adjust it, then click 'Crop Volume'."
            )
        except Exception as e:
            slicer.util.errorDisplay(f"Could not create ROI: {e}")


    def onCropVolume(self):
        roiNode = self.roiSelector.currentNode()
        vol = self.cropVolumeSelector.currentNode() or self.volumeNode
        if not vol:
            slicer.util.warningDisplay("Please select a volume to crop.")
            return
        if not roiNode:
            slicer.util.warningDisplay("Please select an ROI box.")
            return
        self.volumeNode = vol
        self.stepCropStatusLabel.setText("Status: Cropping...")
        slicer.app.processEvents()
        try:
            logic = slicer.modules.cropvolume.logic()
            self.croppedVolume = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLScalarVolumeNode", vol.GetName() + "_cropped"
            )
            logic.CropVoxelBased(roiNode, vol, self.croppedVolume)
            if vol.GetDisplayNode():
                vol.GetDisplayNode().SetVisibility(False)
            slicer.util.setSliceViewerLayers(background=self.croppedVolume)
            self.volumeNode = self.croppedVolume
            # Keep the crop selector in sync so a second crop uses the latest volume
            self.cropVolumeSelector.setCurrentNode(self.croppedVolume)
            self.stepCropStatusLabel.setText("Status: ✅ Volume cropped.")
        except Exception as e:
            self.stepCropStatusLabel.setText(f"Status: ❌ {e}")
            slicer.util.errorDisplay(f"Cropping failed: {e}")

    # ================================================================
    # STEP — BONE SEGMENTATION
    # ================================================================

    def createStep1_5_BoneSegmentation(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step: Create Bone Model")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Threshold the CT to create a 3D bone model. This usually takes 10–30 s."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        self.createBoneModelButton = qt.QPushButton("🦴 Create Bone Model")
        self.createBoneModelButton.setStyleSheet(
            "background-color: #4CAF50; color: white; font-weight: bold; padding: 10px;"
        )
        self.createBoneModelButton.clicked.connect(self.onCreateBoneModel)
        layout.addWidget(self.createBoneModelButton)

        formLayout = qt.QFormLayout()
        self.boneModelSelectorAuto = slicer.qMRMLNodeComboBox()
        self.boneModelSelectorAuto.nodeTypes = ["vtkMRMLModelNode"]
        self.boneModelSelectorAuto.setMRMLScene(slicer.mrmlScene)
        self.boneModelSelectorAuto.addEnabled = False
        self.boneModelSelectorAuto.removeEnabled = False
        self.boneModelSelectorAuto.noneEnabled = True
        self.boneModelSelectorAuto.currentNodeChanged.connect(self.onBoneModelSelected)
        formLayout.addRow("Bone Model:", self.boneModelSelectorAuto)
        layout.addLayout(formLayout)

        self.stepSegStatusLabel = qt.QLabel("Status: Ready to create bone model.")
        self.stepSegStatusLabel.setWordWrap(True)
        layout.addWidget(self.stepSegStatusLabel)

        layout.addStretch(1)
        return widget

    def onBoneModelSelected(self, node):
        if node:
            self.surfaceModel = node
            self.stepSegStatusLabel.setText(f"Status: Selected '{node.GetName()}'.")

    def onCreateBoneModel(self):
        sourceVolume = self.croppedVolume or self.volumeNode
        if not sourceVolume:
            slicer.util.errorDisplay("No volume found.")
            return
        self.stepSegStatusLabel.setText("Status: Creating bone model...")
        slicer.app.processEvents()
        try:
            segNode = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLSegmentationNode", "Bone_Segmentation"
            )
            segNode.SetReferenceImageGeometryParameterFromVolumeNode(sourceVolume)
            segID = segNode.GetSegmentation().AddEmptySegment("Bone", "Bone")

            segEditor = slicer.qMRMLSegmentEditorWidget()
            segEditor.setMRMLScene(slicer.mrmlScene)
            segEditorNode = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLSegmentEditorNode"
            )
            segEditor.setMRMLSegmentEditorNode(segEditorNode)
            segEditor.setSegmentationNode(segNode)
            segEditor.setSourceVolumeNode(sourceVolume)

            minVal, maxVal = sourceVolume.GetImageData().GetScalarRange()
            segEditor.setActiveEffectByName("Threshold")
            eff = segEditor.activeEffect()
            eff.setParameter("MinimumThreshold", "500")
            eff.setParameter("MaximumThreshold", str(maxVal))
            eff.self().onApply()

            segNode.CreateClosedSurfaceRepresentation()
            modelNode = slicer.mrmlScene.AddNewNodeByClass("vtkMRMLModelNode", "Bone")
            logic = slicer.modules.segmentations.logic()
            ok = logic.ExportSegmentToRepresentationNode(
                segNode.GetSegmentation().GetSegment(segID), modelNode
            )
            if not ok:
                raise RuntimeError("Export failed.")

            modelNode.CreateDefaultDisplayNodes()
            dn = modelNode.GetDisplayNode()
            if dn:
                dn.SetColor(0.9, 0.9, 0.8)
                dn.SetOpacity(1.0)
            self.surfaceModel = modelNode
            self.boneModelSelectorAuto.setCurrentNode(modelNode)
            self.boneSegmentationNode = segNode
            if segNode.GetDisplayNode():
                segNode.GetDisplayNode().SetVisibility(False)

            slicer.mrmlScene.RemoveNode(segEditorNode)
            self.stepSegStatusLabel.setText("Status: ✅ Bone model created.")
            slicer.util.showStatusMessage("Bone model created", 3000)
        except Exception as e:
            self.stepSegStatusLabel.setText(f"Status: ❌ {e}")
            slicer.util.errorDisplay(f"Segmentation failed: {e}")

    # ================================================================
    # STEP — LOAD SURFACE
    # ================================================================

    def createStep2_LoadSurface(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step: Load Surface Data")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Choose input mode: a pre-segmented 3D skull model, or a raw CT volume "
            "from which bone surface will be auto-detected."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        modeGroup = qt.QGroupBox("Input Mode")
        modeLayout = qt.QVBoxLayout(modeGroup)
        self.modelModeRadio = qt.QRadioButton("Use Segmented Model")
        self.modelModeRadio.setChecked(True)
        self.modelModeRadio.toggled.connect(self.onInputModeChanged)
        self.volumeModeRadio = qt.QRadioButton("Use CT Volume (auto-detect surface)")
        self.volumeModeRadio.toggled.connect(self.onInputModeChanged)
        modeLayout.addWidget(self.modelModeRadio)
        modeLayout.addWidget(self.volumeModeRadio)
        layout.addWidget(modeGroup)

        self.modelSelectorWidget = qt.QWidget()
        msLayout = qt.QVBoxLayout(self.modelSelectorWidget)
        msLayout.setContentsMargins(0, 0, 0, 0)
        self.surfaceModelSelector = slicer.qMRMLNodeComboBox()
        self.surfaceModelSelector.nodeTypes = ["vtkMRMLModelNode"]
        self.surfaceModelSelector.setMRMLScene(slicer.mrmlScene)
        self.surfaceModelSelector.addEnabled = False
        self.surfaceModelSelector.removeEnabled = False
        self.surfaceModelSelector.noneEnabled = True
        self.surfaceModelSelector.currentNodeChanged.connect(self.onSurfaceModelSelected)
        msLayout.addWidget(qt.QLabel("Surface Model:"))
        msLayout.addWidget(self.surfaceModelSelector)
        layout.addWidget(self.modelSelectorWidget)

        self.volumeSelectorWidget = qt.QWidget()
        vsLayout = qt.QVBoxLayout(self.volumeSelectorWidget)
        vsLayout.setContentsMargins(0, 0, 0, 0)
        self.volumeSelector = slicer.qMRMLNodeComboBox()
        self.volumeSelector.nodeTypes = ["vtkMRMLScalarVolumeNode"]
        self.volumeSelector.setMRMLScene(slicer.mrmlScene)
        self.volumeSelector.addEnabled = False
        self.volumeSelector.removeEnabled = False
        self.volumeSelector.noneEnabled = True
        self.volumeSelector.currentNodeChanged.connect(self.onVolumeSelected)
        vsLayout.addWidget(qt.QLabel("CT Volume:"))
        vsLayout.addWidget(self.volumeSelector)

        thresholdGroup = qt.QGroupBox("Surface Detection Settings")
        thresholdLayout = qt.QFormLayout(thresholdGroup)

        self.suggestThresholdButton = qt.QPushButton("🔍 Suggest HU Threshold")
        self.suggestThresholdButton.setToolTip(
            "Sample voxels (around landmarks if available, else whole volume) "
            "to estimate the bone threshold."
        )
        self.suggestThresholdButton.clicked.connect(self.suggestHUThreshold)
        thresholdLayout.addRow("", self.suggestThresholdButton)

        self.boneThresholdMinSpinBox = qt.QDoubleSpinBox()
        self.boneThresholdMinSpinBox.setRange(-1000, 3000)
        self.boneThresholdMinSpinBox.setValue(300)
        self.boneThresholdMinSpinBox.setSuffix(" HU")
        thresholdLayout.addRow("Bone Threshold (Min):", self.boneThresholdMinSpinBox)

        self.boneThresholdMaxSpinBox = qt.QDoubleSpinBox()
        self.boneThresholdMaxSpinBox.setRange(-1000, 3000)
        self.boneThresholdMaxSpinBox.setValue(3000)
        self.boneThresholdMaxSpinBox.setSuffix(" HU")
        thresholdLayout.addRow("Bone Threshold (Max):", self.boneThresholdMaxSpinBox)

        vsLayout.addWidget(thresholdGroup)
        layout.addWidget(self.volumeSelectorWidget)
        self.volumeSelectorWidget.setVisible(False)

        self.step2StatusLabel = qt.QLabel("Status: Select input data.")
        self.step2StatusLabel.setWordWrap(True)
        layout.addWidget(self.step2StatusLabel)

        layout.addStretch(1)
        return widget

    def suggestHUThreshold(self):
        volume = None
        if self.volumeSelectorWidget.isVisible():
            volume = self.volumeSelector.currentNode()
        volume = volume or self.volumeNode
        if volume is None and hasattr(self, "fhpVolumeSelector"):
            volume = self.fhpVolumeSelector.currentNode()
        if volume is None:
            slicer.util.warningDisplay("No CT volume found. Select one first.")
            return

        imageData = volume.GetImageData()
        dims = imageData.GetDimensions()

        all_values = []
        if self.landmarksNode and self.landmarksNode.GetNumberOfControlPoints() > 0:
            worldToIJK = vtk.vtkMatrix4x4()
            volume.GetRASToIJKMatrix(worldToIJK)
            spacing = volume.GetSpacing()
            sampleRadius = 5.0
            for i in range(self.landmarksNode.GetNumberOfControlPoints()):
                pos = np.zeros(3)
                self.landmarksNode.GetNthControlPointPositionWorld(i, pos)
                ijk = [0, 0, 0, 1]
                worldToIJK.MultiplyPoint([pos[0], pos[1], pos[2], 1.0], ijk)
                i0, j0, k0 = int(round(ijk[0])), int(round(ijk[1])), int(round(ijk[2]))
                radiusIJK = max(2, int(sampleRadius / max(spacing)))
                for di in range(-radiusIJK, radiusIJK + 1):
                    for dj in range(-radiusIJK, radiusIJK + 1):
                        for dk in range(-radiusIJK, radiusIJK + 1):
                            if di*di + dj*dj + dk*dk > radiusIJK * radiusIJK:
                                continue
                            ii, jj, kk = i0+di, j0+dj, k0+dk
                            if ii < 0 or ii >= dims[0] or jj < 0 or jj >= dims[1] or kk < 0 or kk >= dims[2]:
                                continue
                            all_values.append(
                                imageData.GetScalarComponentAsDouble(ii, jj, kk, 0)
                            )
        else:
            # Whole-volume subsampled
            step_i = max(1, dims[0] // 50)
            step_j = max(1, dims[1] // 50)
            step_k = max(1, dims[2] // 50)
            for i in range(0, dims[0], step_i):
                for j in range(0, dims[1], step_j):
                    for k in range(0, dims[2], step_k):
                        all_values.append(imageData.GetScalarComponentAsDouble(i, j, k, 0))

        if len(all_values) < 50:
            slicer.util.warningDisplay("Not enough voxels sampled.")
            return

        all_values = np.array(all_values)
        hist, bin_edges = np.histogram(all_values, bins=100)
        valid = np.where((bin_edges[:-1] > 0) & (bin_edges[:-1] < 2000))[0]
        if len(valid) < 2:
            suggested = 300
        else:
            suggested = int(bin_edges[valid[np.argmin(hist[valid])]])
        suggested = max(100, min(1500, suggested))

        self.boneThresholdMinSpinBox.blockSignals(True)
        self.boneThresholdMinSpinBox.setValue(suggested)
        self.boneThresholdMinSpinBox.blockSignals(False)
        self.step2StatusLabel.setText(f"✅ Threshold suggested: {suggested} HU.")
        print(f"Suggested threshold: {suggested} HU "
              f"(min {np.min(all_values):.0f}, max {np.max(all_values):.0f}, "
              f"n={len(all_values)})")

    def onInputModeChanged(self):
        if self.modelModeRadio.isChecked():
            self.modelSelectorWidget.setVisible(True)
            self.volumeSelectorWidget.setVisible(False)
            self.useVolumeMode = False
            self.step2StatusLabel.setText("Status: Select a segmented model.")
        else:
            self.modelSelectorWidget.setVisible(False)
            self.volumeSelectorWidget.setVisible(True)
            self.useVolumeMode = True
            self.step2StatusLabel.setText("Status: Select a CT volume.")
        self._refreshGate()

    def onSurfaceModelSelected(self, node):
        self.surfaceModel = node
        if node:
            self.step2StatusLabel.setText(f"Status: Selected '{node.GetName()}'.")
        self._refreshGate()

    def onVolumeSelected(self, node):
        self.volumeNode = node
        if node:
            self.step2StatusLabel.setText(f"Status: Selected '{node.GetName()}'.")
            # Keep Crop's selector in sync if the user navigates back
            if hasattr(self, "cropVolumeSelector") and \
                    self.cropVolumeSelector.currentNode() is not node:
                self.cropVolumeSelector.setCurrentNode(node)
        self._refreshGate()

    # ================================================================
    # STEP — LOAD LANDMARKS
    # ================================================================

    def createStep3_LoadLandmarks(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step: Load Hard Tissue Landmarks")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Load the hard tissue landmarks (.mrk.json) that define cylinder placement. "
            "A template can be downloaded."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        self.downloadTemplateButton = qt.QPushButton("Download Template Landmarks")
        self.downloadTemplateButton.setStyleSheet(
            "background-color: #28a745; color: white; font-weight: bold; padding: 8px;"
        )
        self.downloadTemplateButton.clicked.connect(self.onDownloadTemplate)
        layout.addWidget(self.downloadTemplateButton)

        self.loadLandmarksButton = qt.QPushButton("Load Landmarks from Local File")
        self.loadLandmarksButton.setStyleSheet(
            "background-color: #007BFF; color: white; font-weight: bold; padding: 8px;"
        )
        self.loadLandmarksButton.clicked.connect(self.onLoadLandmarks)
        layout.addWidget(self.loadLandmarksButton)

        # Also allow selecting an already-loaded markup node
        formLayout = qt.QFormLayout()
        self.landmarksSelector = slicer.qMRMLNodeComboBox()
        self.landmarksSelector.nodeTypes = ["vtkMRMLMarkupsFiducialNode"]
        self.landmarksSelector.setMRMLScene(slicer.mrmlScene)
        self.landmarksSelector.addEnabled = False
        self.landmarksSelector.removeEnabled = False
        self.landmarksSelector.noneEnabled = True
        self.landmarksSelector.currentNodeChanged.connect(self.onLandmarksNodeSelected)
        formLayout.addRow("Existing Landmarks:", self.landmarksSelector)
        layout.addLayout(formLayout)

        self.step3StatusLabel = qt.QLabel("Status: Waiting for landmarks.")
        self.step3StatusLabel.setWordWrap(True)
        layout.addWidget(self.step3StatusLabel)

        layout.addStretch(1)
        return widget

    def onLandmarksNodeSelected(self, node):
        if node:
            self.landmarksNode = node
            self.step3StatusLabel.setText(
                f"Status: Using '{node.GetName()}' "
                f"({node.GetNumberOfControlPoints()} landmarks)."
            )
            self._refreshGate()

    def onLoadLandmarks(self):
        fileName, _ = qt.QFileDialog.getOpenFileName(
            self, "Load Landmarks", "", "Markup JSON Files (*.mrk.json)"
        )
        if not fileName:
            return
        loaded = slicer.util.loadMarkups(fileName)
        if loaded:
            self.landmarksNode = loaded
            self.landmarksSelector.setCurrentNode(loaded)
            self.step3StatusLabel.setText(
                f"Status: Loaded '{loaded.GetName()}' "
                f"({loaded.GetNumberOfControlPoints()} landmarks)."
            )
            self._refreshGate()
            slicer.util.showStatusMessage("Landmarks loaded", 3000)
        else:
            slicer.util.errorDisplay(f"Failed to load {fileName}.")

    def onDownloadTemplate(self):
        import urllib.request
        import tempfile
        self.step3StatusLabel.setText("Status: Downloading template...")
        slicer.app.processEvents()
        url = "https://github.com/user-attachments/files/25114784/FSTT.Hard.tissue.mrk.json"
        try:
            path = os.path.join(
                tempfile.gettempdir(), "FSTT_Hard_tissue_template.mrk.json"
            )
            urllib.request.urlretrieve(url, path)
            loaded = slicer.util.loadMarkups(path)
            if loaded:
                loaded.SetName("FSTT Hard tissue")
                self.landmarksNode = loaded
                self.landmarksSelector.setCurrentNode(loaded)
                self.step3StatusLabel.setText(
                    f"Status: Loaded template ({loaded.GetNumberOfControlPoints()} landmarks)."
                )
                self._refreshGate()
            else:
                slicer.util.errorDisplay("Failed to load downloaded template.")
        except Exception as e:
            self.step3StatusLabel.setText(f"Status: Error: {e}")
            slicer.util.errorDisplay(f"Download failed: {e}")

    # ================================================================
    # STEP — LANDMARK HELPERS
    # ================================================================

    def createStep3_5_LandmarkHelpers(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step 3.5: Landmark Placement Helpers (Optional)")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Use these tools to place derived landmarks (Type II/III) from Type I positions."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        scroll = qt.QScrollArea()
        scroll.setWidgetResizable(True)
        scroll.setMinimumHeight(400)
        content = qt.QWidget()
        sLayout = qt.QVBoxLayout(content)
        sLayout.setSpacing(15)

        # Midpoints
        mg = qt.QGroupBox("Midpoint Helpers")
        ml = qt.QVBoxLayout(mg)
        for name, a, b in [
            ("mn", "n", "rhi"), ("mp", "ss", "pr"), ("gn", "pg", "me"),
            ("mmbR", "pg", "goR"), ("mmbL", "pg", "goL"),
        ]:
            row = qt.QHBoxLayout()
            row.addWidget(qt.QLabel(f"<b>{name}</b> (midpoint of {a}–{b}):"))
            btn = qt.QPushButton("Calculate and Place")
            btn.clicked.connect(lambda _, n=name, x=a, y=b: self.calculateMidpoint(n, x, y))
            row.addWidget(btn)
            row.addStretch()
            ml.addLayout(row)
        sLayout.addWidget(mg)

        # Lateral offset
        lg = qt.QGroupBox("Lateral Offset Helpers")
        ll = qt.QVBoxLayout(lg)
        ll.addWidget(qt.QLabel("Note: alL and alR must be placed first."))
        row = qt.QHBoxLayout()
        row.addWidget(qt.QLabel("<b>acL/acR</b> (5 mm lateral to alL/alR):"))
        acBtn = qt.QPushButton("Calculate and Place Both")
        acBtn.clicked.connect(self.calculateAcLandmarks)
        row.addWidget(acBtn)
        row.addStretch()
        ll.addLayout(row)
        sLayout.addWidget(lg)

        # Gonion
        gg = qt.QGroupBox("Gonion (go) Helpers — Line Intersection")
        gl = qt.QVBoxLayout(gg)
        gl.addWidget(qt.QLabel(
            "Draw two lines per side: ramus margin and corpus margin. "
            "Tool places go at the intersection."
        ))
        for side in ("R", "L"):
            row = qt.QHBoxLayout()
            row.addWidget(qt.QLabel(f"<b>go{side}:</b>"))
            b1 = qt.QPushButton(f"Draw Ramus ({side})")
            b1.clicked.connect(lambda _, s=side: self.startDrawingLine(f"ramus{s}"))
            row.addWidget(b1)
            b2 = qt.QPushButton(f"Draw Corpus ({side})")
            b2.clicked.connect(lambda _, s=side: self.startDrawingLine(f"corpus{s}"))
            row.addWidget(b2)
            b3 = qt.QPushButton(f"Calculate go{side}")
            b3.clicked.connect(lambda _, s=side: self.calculateGonion(s))
            row.addWidget(b3)
            row.addStretch()
            gl.addLayout(row)
        sLayout.addWidget(gg)

        # Orbital
        og = qt.QGroupBox("Orbital (mso/mio) Helpers")
        ol = qt.QVBoxLayout(og)
        ol.addWidget(qt.QLabel(
            "Draw a closed curve around each orbit. Tool finds the vertical bisector and "
            "places mso (superior) and mio (inferior)."
        ))
        for side in ("R", "L"):
            row = qt.QHBoxLayout()
            row.addWidget(qt.QLabel(f"<b>{side} orbit:</b>"))
            b1 = qt.QPushButton(f"Draw Curve ({side})")
            b1.clicked.connect(lambda _, s=side: self.startDrawingCurve(f"orbit{s}"))
            row.addWidget(b1)
            b2 = qt.QPushButton(f"Calculate mso{side}/mio{side}")
            b2.clicked.connect(lambda _, s=side: self.calculateOrbitalLandmarks(s))
            row.addWidget(b2)
            row.addStretch()
            ol.addLayout(row)
        sLayout.addWidget(og)

        sLayout.addStretch()
        scroll.setWidget(content)
        layout.addWidget(scroll)

        self.step3_5StatusLabel = qt.QLabel(
            "Status: Use the helpers above to place derived landmarks."
        )
        self.step3_5StatusLabel.setWordWrap(True)
        layout.addWidget(self.step3_5StatusLabel)
        layout.addStretch(1)
        return widget

    # ----- Landmark access helpers -----

    def _get_landmark_pos(self, label):
        if not self.landmarksNode:
            return None
        for i in range(self.landmarksNode.GetNumberOfControlPoints()):
            if self.landmarksNode.GetNthControlPointLabel(i) == label:
                pos = np.zeros(3)
                self.landmarksNode.GetNthControlPointPositionWorld(i, pos)
                return pos
        return None

    def _place_or_update_landmark(self, label, pos):
        if not self.landmarksNode:
            return
        for i in range(self.landmarksNode.GetNumberOfControlPoints()):
            if self.landmarksNode.GetNthControlPointLabel(i) == label:
                self.landmarksNode.SetNthControlPointPositionWorld(i, pos)
                return
        self.landmarksNode.AddControlPoint(pos, label)

    def _update_landmark_position(self, node, label, pos):
        if node is None:
            return
        for i in range(node.GetNumberOfControlPoints()):
            if node.GetNthControlPointLabel(i) == label:
                node.SetNthControlPointPositionWorld(i, pos)
                return

    # ----- Helper calculations -----

    def calculateMidpoint(self, targetLabel, a, b):
        if not self.landmarksNode:
            slicer.util.warningDisplay("Please load landmarks first.")
            return
        p1 = self._get_landmark_pos(a)
        p2 = self._get_landmark_pos(b)
        if p1 is None or p2 is None:
            slicer.util.warningDisplay(f"Both {a} and {b} are required.")
            return
        mid = (p1 + p2) / 2.0
        self._place_or_update_landmark(targetLabel, mid)
        if self.surfaceModel:
            self.snapLandmarkToSurface(targetLabel)
        self.step3_5StatusLabel.setText(f"Status: {targetLabel} placed and snapped.")

    def calculateAcLandmarks(self):
        """Place acL and acR as 5 mm lateral to alL and alR.
        Lateral direction is derived from the n → me midline axis (crossed with
        world +Z), so this works without FHP realignment."""
        if not self.landmarksNode:
            slicer.util.warningDisplay("Please load landmarks first.")
            return
        alL = self._get_landmark_pos("alL")
        alR = self._get_landmark_pos("alR")
        if alL is None or alR is None:
            slicer.util.warningDisplay("alL and alR must be placed first.")
            return

        n_pos = self._get_landmark_pos("n")
        me_pos = self._get_landmark_pos("me")

        lateral_axis = np.array([1.0, 0.0, 0.0])
        if n_pos is not None and me_pos is not None:
            midline = me_pos - n_pos
            mag = np.linalg.norm(midline)
            if mag > 1e-6:
                midline = midline / mag
                lateral_raw = np.cross(midline, np.array([0.0, 0.0, 1.0]))
                mag2 = np.linalg.norm(lateral_raw)
                if mag2 > 1e-3:
                    lateral_axis = lateral_raw / mag2

        # Decide which sign is "patient right" — alR should be on the +lateral side
        # of the alL→alR axis.  Simple heuristic: if alR.x > alL.x in the original
        # orientation, lateral_axis points right.
        right_dir = lateral_axis if alR[0] >= alL[0] else -lateral_axis
        left_dir = -right_dir

        offset = 5.0
        acR_pos = alR + right_dir * offset
        acL_pos = alL + left_dir * offset

        self._place_or_update_landmark("acR", acR_pos)
        self._place_or_update_landmark("acL", acL_pos)

        if self.surfaceModel:
            self.snapLandmarkToSurface("acL")
            self.snapLandmarkToSurface("acR")

        self.step3_5StatusLabel.setText(
            "Status: acL and acR placed 5 mm lateral (midline-derived axis)."
        )

    def snapLandmarkToSurface(self, label):
        if not self.surfaceModel or not self.landmarksNode:
            return
        try:
            idx = -1
            for i in range(self.landmarksNode.GetNumberOfControlPoints()):
                if self.landmarksNode.GetNthControlPointLabel(i) == label:
                    idx = i
                    break
            if idx < 0:
                return
            curPos = np.zeros(3)
            self.landmarksNode.GetNthControlPointPositionWorld(idx, curPos)

            polyData = self.surfaceModel.GetPolyData()
            locator = vtk.vtkStaticCellLocator()
            locator.SetDataSet(polyData)
            locator.BuildLocator()

            closest = [0.0, 0.0, 0.0]
            cellId = vtk.reference(-1)
            subId = vtk.reference(0)
            dist2 = vtk.reference(0.0)
            locator.FindClosestPoint(curPos, closest, cellId, subId, dist2)
            if cellId.get() < 0:
                return
            if np.sqrt(dist2.get()) < 10.0:
                self.landmarksNode.SetNthControlPointPositionWorld(idx, closest)
        except Exception as e:
            print(f"Snap error for {label}: {e}")

    def startDrawingLine(self, lineType):
        try:
            if lineType in self.constructionLines:
                lineNode = self.constructionLines[lineType]
            else:
                lineNode = slicer.mrmlScene.AddNewNodeByClass(
                    "vtkMRMLMarkupsLineNode", f"construction_line_{lineType}"
                )
                lineNode.GetDisplayNode().SetSelectedColor(1, 1, 0)
                lineNode.GetDisplayNode().SetLineThickness(0.5)
                self.constructionLines[lineType] = lineNode
            lineNode.RemoveAllControlPoints()
            slicer.modules.markups.logic().SetActiveListID(lineNode)
            interaction = slicer.app.applicationLogic().GetInteractionNode()
            interaction.SetCurrentInteractionMode(interaction.Place)
            slicer.util.showStatusMessage(f"Draw the {lineType} line (2 points).", 3000)
        except Exception as e:
            slicer.util.errorDisplay(f"Error starting line: {e}")

    def findLineIntersection3D(self, p1, p2, p3, p4):
        d1 = p2 - p1
        d2 = p4 - p3
        n1, n2 = np.linalg.norm(d1), np.linalg.norm(d2)
        if n1 < 1e-6 or n2 < 1e-6:
            return None
        d1, d2 = d1 / n1, d2 / n2
        w = p1 - p3
        a, b, c = d1.dot(d1), d1.dot(d2), d2.dot(d2)
        d, e = d1.dot(w), d2.dot(w)
        denom = a * c - b * b
        if abs(denom) < 1e-6:
            return None
        t1 = (b * e - c * d) / denom
        t2 = (a * e - b * d) / denom
        c1 = p1 + t1 * d1
        c2 = p3 + t2 * d2
        return (c1 + c2) / 2.0, np.linalg.norm(c1 - c2)

    def calculateGonion(self, side):
        if not self.landmarksNode:
            slicer.util.warningDisplay("Load landmarks first.")
            return
        rk, ck = f"ramus{side}", f"corpus{side}"
        if rk not in self.constructionLines or ck not in self.constructionLines:
            slicer.util.warningDisplay(f"Draw both ramus and corpus lines for {side}.")
            return
        rl = self.constructionLines[rk]
        cl = self.constructionLines[ck]
        if rl.GetNumberOfControlPoints() < 2 or cl.GetNumberOfControlPoints() < 2:
            slicer.util.warningDisplay("Each line needs 2 points.")
            return
        rp1, rp2 = np.zeros(3), np.zeros(3)
        rl.GetNthControlPointPositionWorld(0, rp1)
        rl.GetNthControlPointPositionWorld(1, rp2)
        cp1, cp2 = np.zeros(3), np.zeros(3)
        cl.GetNthControlPointPositionWorld(0, cp1)
        cl.GetNthControlPointPositionWorld(1, cp2)
        result = self.findLineIntersection3D(rp1, rp2, cp1, cp2)
        if result is None:
            slicer.util.warningDisplay("Lines parallel or invalid.")
            return
        intersection, dist = result
        if dist > 10.0:
            if not slicer.util.confirmYesNoDisplay(
                f"Lines are {dist:.1f} mm apart. Place go{side} anyway?"
            ):
                return
        goLabel = f"go{side}"
        self._place_or_update_landmark(goLabel, intersection)
        if self.surfaceModel:
            self.snapLandmarkToSurface(goLabel)
        self.step3_5StatusLabel.setText(
            f"Status: {goLabel} placed (line distance {dist:.1f} mm)."
        )

    def startDrawingCurve(self, curveType):
        try:
            if curveType in self.orbitCurves:
                curveNode = self.orbitCurves[curveType]
            else:
                curveNode = slicer.mrmlScene.AddNewNodeByClass(
                    "vtkMRMLMarkupsClosedCurveNode", f"orbit_curve_{curveType}"
                )
                curveNode.GetDisplayNode().SetSelectedColor(0, 1, 1)
                curveNode.GetDisplayNode().SetLineThickness(0.5)
                self.orbitCurves[curveType] = curveNode
            curveNode.RemoveAllControlPoints()
            slicer.modules.markups.logic().SetActiveListID(curveNode)
            interaction = slicer.app.applicationLogic().GetInteractionNode()
            interaction.SetCurrentInteractionMode(interaction.Place)
            slicer.util.showStatusMessage(
                f"Draw closed curve around {curveType} orbit.", 3000
            )
        except Exception as e:
            slicer.util.errorDisplay(f"Error starting curve: {e}")

    def calculateOrbitalLandmarks(self, side):
        if not self.landmarksNode:
            slicer.util.warningDisplay("Load landmarks first.")
            return
        key = f"orbit{side}"
        if key not in self.orbitCurves:
            slicer.util.warningDisplay(f"Draw the {side} orbit curve first.")
            return
        curveNode = self.orbitCurves[key]
        if curveNode.GetNumberOfControlPoints() < 3:
            slicer.util.warningDisplay("Orbit curve needs ≥3 points.")
            return
        pts = []
        for i in range(curveNode.GetNumberOfControlPoints()):
            p = np.zeros(3)
            curveNode.GetNthControlPointPositionWorld(i, p)
            pts.append(p)
        pts = np.array(pts)
        midX = (pts[:, 0].max() + pts[:, 0].min()) / 2.0
        near = pts[np.abs(pts[:, 0] - midX) < 5.0]
        if len(near) < 2:
            near = pts
        mso_pos = near[np.argmax(near[:, 2])]
        mio_pos = near[np.argmin(near[:, 2])]
        self._place_or_update_landmark(f"mso{side}", mso_pos)
        self._place_or_update_landmark(f"mio{side}", mio_pos)
        if self.surfaceModel:
            self.snapLandmarkToSurface(f"mso{side}")
            self.snapLandmarkToSurface(f"mio{side}")
        self.step3_5StatusLabel.setText(
            f"Status: mso{side} and mio{side} placed and snapped."
        )

    # ================================================================
    # STEP — GENERATE PEGS
    # ================================================================

    def createStep4_GeneratePegs(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step 4: Generate Cylinders")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Cylinders are placed perpendicular to the bone surface at each landmark, "
            "with length equal to the FSTT mean (SD endpoints optional).\n\n"
            "<b>Reference:</b> Hona & Stephan (2024), Int J Legal Med 138(2):519–535."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)

        formLayout = qt.QFormLayout()

        self.pegRadiusSpinBox = qt.QDoubleSpinBox()
        self.pegRadiusSpinBox.setRange(0.5, 10.0)
        self.pegRadiusSpinBox.setValue(1.5)
        self.pegRadiusSpinBox.setSuffix(" mm")
        formLayout.addRow("Peg Radius:", self.pegRadiusSpinBox)

        self.perpendicularityWeightSlider = qt.QSlider(qt.Qt.Horizontal)
        self.perpendicularityWeightSlider.setRange(0, 100)
        self.perpendicularityWeightSlider.setValue(100)   # pure geometric default
        self.perpendicularityWeightSlider.setTickPosition(qt.QSlider.TicksBelow)
        self.perpendicularityWeightSlider.setTickInterval(10)
        self.perpendicularityWeightSlider.setToolTip(
            "0 = pure anatomical direction\n100 = pure surface perpendicular"
        )
        weightRow = qt.QHBoxLayout()
        weightRow.addWidget(qt.QLabel("0 (Anatomical)"))
        weightRow.addWidget(self.perpendicularityWeightSlider)
        weightRow.addWidget(qt.QLabel("100 (Perpendicular)"))
        formLayout.addRow("Perpendicularity Weight:", weightRow)

        self.showSDEndpointsCheckbox = qt.QCheckBox("Show ± SD Endpoints")
        self.showSDEndpointsCheckbox.setChecked(False)
        formLayout.addRow("", self.showSDEndpointsCheckbox)

        layout.addLayout(formLayout)

        self.generatePegsButton = qt.QPushButton("Generate Cylinders")
        self.generatePegsButton.setStyleSheet(
            "background-color: #28a745; color: white; font-weight: bold; padding: 10px;"
        )
        self.generatePegsButton.clicked.connect(self.onGeneratePegs)
        layout.addWidget(self.generatePegsButton, 0, qt.Qt.AlignHCenter)

        # --- Progress tracker ---
        self.progressGroup = qt.QGroupBox("Generation Progress")
        self.progressGroup.setVisible(False)
        progressLayout = qt.QVBoxLayout(self.progressGroup)

        self.progressBar = qt.QProgressBar()
        self.progressBar.setRange(0, 100)
        self.progressBar.setValue(0)
        self.progressBar.setTextVisible(True)
        self.progressBar.setFormat("%p% (%v/%m)")
        progressLayout.addWidget(self.progressBar)

        self.progressDetailLabel = qt.QLabel("")
        self.progressDetailLabel.setStyleSheet("color: #555; font-size: 11px;")
        self.progressDetailLabel.setWordWrap(True)
        progressLayout.addWidget(self.progressDetailLabel)

        layout.addWidget(self.progressGroup)
        # --- end progress tracker ---

        self.step4StatusLabel = qt.QLabel("Status: Ready to generate cylinders.")
        self.step4StatusLabel.setWordWrap(True)
        layout.addWidget(self.step4StatusLabel)

        # Visibility controls
        self.visibilityControlsWidget = qt.QGroupBox("Visibility Controls")
        self.visibilityControlsWidget.setVisible(False)
        vLayout = qt.QVBoxLayout(self.visibilityControlsWidget)

        def _add_row(title, buttons):
            vLayout.addWidget(qt.QLabel(f"<b>{title}</b>"))
            row = qt.QHBoxLayout()
            for txt, slot in buttons:
                b = qt.QPushButton(txt)
                b.clicked.connect(slot)
                row.addWidget(b)
            vLayout.addLayout(row)

        _add_row("Cylinders:", [
            ("Show All", lambda: self.setVisibility("cylinders", "all", True)),
            ("Hide All", lambda: self.setVisibility("cylinders", "all", False)),
            ("Mean Only", lambda: self.setVisibility("cylinders", "mean", True)),
            ("± SD Only", lambda: self.setVisibility("cylinders", "sd", True)),
        ])
        _add_row("Lines:", [
            ("Show All", lambda: self.setVisibility("lines", "all", True)),
            ("Hide All", lambda: self.setVisibility("lines", "all", False)),
            ("Mean Only", lambda: self.setVisibility("lines", "mean", True)),
            ("± SD Only", lambda: self.setVisibility("lines", "sd", True)),
        ])
        _add_row("Soft Tissue Landmarks:", [
            ("Show All", lambda: self.setVisibility("landmarks", "all", True)),
            ("Hide All", lambda: self.setVisibility("landmarks", "all", False)),
            ("Mean Only", lambda: self.setVisibility("landmarks", "mean", True)),
            ("± SD Only", lambda: self.setVisibility("landmarks", "sd", True)),
        ])
        layout.addWidget(self.visibilityControlsWidget)

        layout.addStretch(1)
        return widget

    def onGeneratePegs(self):
        if not self.landmarksNode:
            slicer.util.warningDisplay("Load landmarks first (Step 3).")
            return
        if not self.useVolumeMode and not self.surfaceModel:
            current = self.surfaceModelSelector.currentNode()
            if current:
                self.surfaceModel = current
        if self.useVolumeMode and not self.volumeNode:
            current = self.volumeSelector.currentNode()
            if current:
                self.volumeNode = current

        if self.useVolumeMode:
            if not self.volumeNode:
                slicer.util.warningDisplay("Select a CT volume first (Step 2).")
                return
            self._generatePegs(mode="volume")
        else:
            if not self.surfaceModel:
                slicer.util.warningDisplay("Select a surface model first (Step 2).")
                return
            self._generatePegs(mode="model")

    # ----- Geometry helpers -----

    def _getModelCentroid(self):
        polyData = self.surfaceModel.GetPolyData()
        com = vtk.vtkCenterOfMass()
        com.SetInputData(polyData)
        com.SetUseScalarsAsWeights(False)
        com.Update()
        return np.array(com.GetCenter())

    def _getVolumeCentroid(self):
        imageData = self.volumeNode.GetImageData()
        dims = imageData.GetDimensions()
        ijkToWorld = vtk.vtkMatrix4x4()
        self.volumeNode.GetIJKToRASMatrix(ijkToWorld)
        cIJK = [dims[0] / 2.0, dims[1] / 2.0, dims[2] / 2.0, 1.0]
        cW = [0.0, 0.0, 0.0, 1.0]
        ijkToWorld.MultiplyPoint(cIJK, cW)
        return np.array(cW[:3])

    def _getModelSurfaceNormal(self, landmarkPos, centroid):
        """Closest-triangle face normal, sign-disambiguated by PCA reference.

        The closest triangle's face normal is the perpendicular to the local
        tangent plane (Cavanagh & Steyn geometry). Its sign is ambiguous on
        concave or thin-sheet geometry (e.g. goL at the mandibular angle),
        where the centroid heuristic picks the wrong side.  We sign-align
        against a PCA normal fitted to triangles within 4 mm — which is what
        the standalone diagnostic verified.
        """
        self._last_normal_was_flipped = False

        polyData = self.surfaceModel.GetPolyData()
        if polyData is None or polyData.GetNumberOfCells() == 0:
            return None
        locator = vtk.vtkStaticCellLocator()
        locator.SetDataSet(polyData)
        locator.BuildLocator()

        closest = [0.0, 0.0, 0.0]
        cellId = vtk.reference(-1)
        subId = vtk.reference(0)
        dist2 = vtk.reference(0.0)
        locator.FindClosestPoint(landmarkPos, closest, cellId, subId, dist2)
        cid = cellId.get()
        if cid < 0:
            return None
        cell = polyData.GetCell(cid)
        if cell is None or cell.GetNumberOfPoints() < 3:
            return None
        p0 = np.array(cell.GetPoints().GetPoint(0))
        p1 = np.array(cell.GetPoints().GetPoint(1))
        p2 = np.array(cell.GetPoints().GetPoint(2))
        normal = np.cross(p1 - p0, p2 - p0)
        mag = np.linalg.norm(normal)
        if mag < 1e-10:
            return None
        normal = normal / mag

        # ---- Sign disambiguation ----
        if self.use_pca_sign_model:
            reference = self._pca_reference_normal(landmarkPos, centroid)
            if reference is not None:
                if np.dot(normal, reference) < 0:
                    normal = -normal
                    self._last_normal_was_flipped = True
            else:
                if centroid is not None:
                    radial = landmarkPos - centroid
                    if np.dot(normal, radial) < 0:
                        normal = -normal
        else:
            if centroid is not None:
                radial = landmarkPos - centroid
                if np.dot(normal, radial) < 0:
                    normal = -normal

        return normal

    def _pca_reference_normal(self, landmarkPos, centroid, radius=4.0):
        """PCA normal over mesh triangles within `radius` of the landmark."""
        if self.surfaceModel is None:
            return None
        pd = self.surfaceModel.GetPolyData()
        if pd is None or pd.GetNumberOfCells() == 0:
            return None

        ploc = vtk.vtkStaticPointLocator()
        ploc.SetDataSet(pd)
        ploc.BuildLocator()

        pid_list = vtk.vtkIdList()
        ploc.FindPointsWithinRadius(float(radius), landmarkPos.tolist(), pid_list)
        if pid_list.GetNumberOfIds() < 4:
            pid_list = vtk.vtkIdList()
            ploc.FindPointsWithinRadius(
                float(radius * 2.0), landmarkPos.tolist(), pid_list)
        if pid_list.GetNumberOfIds() < 4:
            return None

        seen = set()
        pts = []
        for pi in range(pid_list.GetNumberOfIds()):
            pid = pid_list.GetId(pi)
            cell_ids = vtk.vtkIdList()
            pd.GetPointCells(pid, cell_ids)
            for ci in range(cell_ids.GetNumberOfIds()):
                cid = cell_ids.GetId(ci)
                if cid in seen:
                    continue
                seen.add(cid)
                cell = pd.GetCell(cid)
                if cell is None:
                    continue
                for j in range(cell.GetNumberOfPoints()):
                    pts.append(np.array(cell.GetPoints().GetPoint(j)))

        if len(pts) < 4:
            return None

        pts = np.array(pts)
        center = pts.mean(axis=0)
        cov = np.cov((pts - center).T)
        vals, vecs = np.linalg.eigh(cov)
        ref = vecs[:, np.argmin(vals)]

        if centroid is not None and np.dot(ref, landmarkPos - centroid) < 0:
            ref = -ref
        return ref / np.linalg.norm(ref)

    def _pca_reference_normal_volume(self, landmarkPos, centroid,
                                      boneThreshold, radius_mm=4.0):
        """PCA normal over bone voxels within `radius_mm` of the landmark."""
        if self.volumeNode is None:
            return None
        imageData = self.volumeNode.GetImageData()
        dims = imageData.GetDimensions()
        spacing = self.volumeNode.GetSpacing()

        w2i = vtk.vtkMatrix4x4()
        self.volumeNode.GetRASToIJKMatrix(w2i)
        ijk = [0.0, 0.0, 0.0, 1.0]
        w2i.MultiplyPoint(
            [landmarkPos[0], landmarkPos[1], landmarkPos[2], 1.0], ijk)
        i0, j0, k0 = int(round(ijk[0])), int(round(ijk[1])), int(round(ijk[2]))

        i2w = vtk.vtkMatrix4x4()
        self.volumeNode.GetIJKToRASMatrix(i2w)

        rI = int(np.ceil(radius_mm / max(spacing)))
        pts = []
        for di in range(-rI, rI + 1):
            for dj in range(-rI, rI + 1):
                for dk in range(-rI, rI + 1):
                    ii, jj, kk = i0 + di, j0 + dj, k0 + dk
                    if ii < 0 or ii >= dims[0] or \
                       jj < 0 or jj >= dims[1] or \
                       kk < 0 or kk >= dims[2]:
                        continue
                    if imageData.GetScalarComponentAsDouble(ii, jj, kk, 0) < boneThreshold:
                        continue
                    w = [0.0, 0.0, 0.0, 1.0]
                    i2w.MultiplyPoint([ii, jj, kk, 1.0], w)
                    pts.append(np.array(w[:3]))

        if len(pts) < 4:
            return None

        pts = np.array(pts)
        c = pts.mean(axis=0)
        cov = np.cov((pts - c).T)
        vals, vecs = np.linalg.eigh(cov)
        ref = vecs[:, np.argmin(vals)]

        if centroid is not None and np.dot(ref, landmarkPos - centroid) < 0:
            ref = -ref
        return ref / np.linalg.norm(ref)

    def _findNearestBoneVoxel(self, i0, j0, k0, dims, imageData, threshold, maxR=25):
        if imageData.GetScalarComponentAsDouble(i0, j0, k0, 0) >= threshold:
            return (i0, j0, k0)
        for r in range(1, maxR):
            for di in range(-r, r + 1):
                for dj in range(-r, r + 1):
                    for dk in range(-r, r + 1):
                        if di * di + dj * dj + dk * dk > r * r:
                            continue
                        i, j, k = i0 + di, j0 + dj, k0 + dk
                        if i < 0 or i >= dims[0] or j < 0 or j >= dims[1] or k < 0 or k >= dims[2]:
                            continue
                        if imageData.GetScalarComponentAsDouble(i, j, k, 0) >= threshold:
                            return (i, j, k)
        return None

    def _getVolumeSurfaceNormal(self, landmarkPos, centroid, boneThreshold):
        """Isosurface gradient at the bone boundary, sign-disambiguated by
        voxel-based PCA reference (if enabled).
        """
        self._last_normal_was_flipped = False
        if self.volumeNode is None:
            return None
        imageData = self.volumeNode.GetImageData()
        dims = imageData.GetDimensions()
        spacing = self.volumeNode.GetSpacing()

        worldToIJK = vtk.vtkMatrix4x4()
        self.volumeNode.GetRASToIJKMatrix(worldToIJK)
        ijk = [0, 0, 0, 1]
        worldToIJK.MultiplyPoint(
            [landmarkPos[0], landmarkPos[1], landmarkPos[2], 1.0], ijk
        )
        i0, j0, k0 = int(round(ijk[0])), int(round(ijk[1])), int(round(ijk[2]))

        bone = self._findNearestBoneVoxel(i0, j0, k0, dims, imageData, boneThreshold)
        if bone is None:
            return None
        bi, bj, bk = bone

        def sample(i, j, k):
            i = max(0, min(dims[0] - 1, i))
            j = max(0, min(dims[1] - 1, j))
            k = max(0, min(dims[2] - 1, k))
            return imageData.GetScalarComponentAsDouble(i, j, k, 0)

        def gradient(i, j, k):
            gx = (sample(i + 1, j, k) - sample(i - 1, j, k)) / (2.0 * spacing[0])
            gy = (sample(i, j + 1, k) - sample(i, j - 1, k)) / (2.0 * spacing[1])
            gz = (sample(i, j, k + 1) - sample(i, j, k - 1)) / (2.0 * spacing[2])
            return np.array([gx, gy, gz])

        normals_sum = np.zeros(3)
        count = 0
        for di in (-1, 0, 1):
            for dj in (-1, 0, 1):
                for dk in (-1, 0, 1):
                    ii, jj, kk = bi + di, bj + dj, bk + dk
                    if ii < 1 or ii >= dims[0] - 1 or \
                       jj < 1 or jj >= dims[1] - 1 or \
                       kk < 1 or kk >= dims[2] - 1:
                        continue
                    g = gradient(ii, jj, kk)
                    mg = np.linalg.norm(g)
                    if mg < 1e-6:
                        continue
                    normals_sum += -g / mg
                    count += 1

        if count == 0 or np.linalg.norm(normals_sum) < 1e-6:
            return None
        normal = normals_sum / np.linalg.norm(normals_sum)

        # ---- Sign disambiguation ----
        if self.use_pca_sign_volume:
            reference = self._pca_reference_normal_volume(
                landmarkPos, centroid, boneThreshold)
            if reference is not None:
                if np.dot(normal, reference) < 0:
                    normal = -normal
                    self._last_normal_was_flipped = True
            else:
                if centroid is not None:
                    radial = landmarkPos - centroid
                    if np.dot(normal, radial) < 0:
                        normal = -normal
        else:
            if centroid is not None:
                radial = landmarkPos - centroid
                if np.dot(normal, radial) < 0:
                    normal = -normal

        return normal

    def getAnatomicalPegDirection(self, label, landmarkPos, surfaceNormal, centroid,
                                  base_weight=1.0):
        """
        Blend pure geometric perpendicular (base_weight=1) with a fixed anatomical
        direction (base_weight=0).  The user's slider controls base_weight.
        """
        radial = landmarkPos - centroid
        mag = np.linalg.norm(radial)
        radial = radial / mag if mag > 1e-6 else np.array([0.0, 1.0, 0.0])

        ant = np.array([0.0, 1.0, 0.0])
        post = np.array([0.0, -1.0, 0.0])
        sup = np.array([0.0, 0.0, 1.0])
        inf = np.array([0.0, 0.0, -1.0])
        right = np.array([1.0, 0.0, 0.0])
        left = np.array([-1.0, 0.0, 0.0])

        def blend(anatomical, normal, w):
            d = w * normal + (1.0 - w) * anatomical
            n = np.linalg.norm(d)
            if n < 1e-6:
                na = np.linalg.norm(anatomical)
                return anatomical / na if na > 1e-6 else normal
            return d / n

        w = base_weight  # no clamping — honour slider

        # Midline
        if label == 'v':        return blend(sup, surfaceNormal, w)
        if label == 'op':       return blend(post, surfaceNormal, w)
        if label == 'g':        return blend(0.7 * ant + 0.3 * sup, surfaceNormal, w)
        if label == 'n':        return blend(ant, surfaceNormal, w)
        if label == 'mn':       return blend(ant, surfaceNormal, w)
        if label == 'rhi':      return blend(0.8 * ant + 0.2 * inf, surfaceNormal, w)
        if label == 'ss':       return blend(0.7 * ant + 0.3 * inf, surfaceNormal, w)
        if label == 'mp':       return blend(ant, surfaceNormal, w)
        if label == 'pr':       return blend(ant, surfaceNormal, w)
        if label == 'id':       return blend(0.7 * ant + 0.3 * inf, surfaceNormal, w)
        if label == 'sm':       return blend(ant, surfaceNormal, w)
        if label == 'pg':       return blend(ant, surfaceNormal, w)
        if label == 'gn':       return blend(0.6 * ant + 0.4 * inf, surfaceNormal, w)
        if label == 'me':       return blend(0.3 * ant + 0.7 * inf, surfaceNormal, w)

        # Bilateral
        lat = left if label.endswith("L") else right
        l = label.lower()
        if 'mso' in l:          return blend(0.7 * sup + 0.3 * lat, surfaceNormal, w)
        if 'mio' in l:          return blend(0.6 * ant + 0.4 * lat, surfaceNormal, w)
        if l.startswith('ac'):  return blend(0.6 * lat + 0.4 * ant, surfaceNormal, w)
        if l.startswith('zy'):  return blend(0.8 * lat + 0.2 * post, surfaceNormal, w)
        if l.startswith('sc'):  return blend(0.5 * ant + 0.5 * lat, surfaceNormal, w)
        if l.startswith('ic'):  return blend(0.5 * ant + 0.3 * lat + 0.2 * inf, surfaceNormal, w)
        if 'ecm2' in l:         return blend(0.7 * lat + 0.3 * post, surfaceNormal, w)
        if l.startswith('go'):  return blend(0.5 * lat + 0.3 * inf + 0.2 * post, surfaceNormal, w)
        if l.startswith('mmb'): return blend(0.5 * lat + 0.2 * inf + 0.3 * ant, surfaceNormal, w)
        if l.startswith('mr'):  return blend(0.6 * lat + 0.4 * post, surfaceNormal, w)
        return blend(radial, surfaceNormal, w)

    # ----- Core peg generation -----
    def _set_markup_slice_visibility(self, node, visible=True, color=None):
        """Make a markup or model visible in 2D slice views.
        Works on Slicer 5.x (SetSliceViewVisibility); falls back to
        SetVisibility2D on older versions."""
        if node is None:
            return
        dn = node.GetDisplayNode()
        if dn is None:
            return
        try:
            dn.SetSliceViewVisibility(visible)
        except AttributeError:
            try:
                dn.SetVisibility2D(visible)
            except AttributeError:
                pass
        if color is not None and hasattr(dn, "SetColor"):
            dn.SetColor(*color)
        slicer.util.forceRenderAllViews()

        if color is not None and hasattr(dn, "SetColor"):
            dn.SetColor(*color)
        slicer.util.forceRenderAllViews()

    def _ensure_markup_visible(self, node, glyph_scale=None):
        """Force a markup node visible in both 3D and 2D.
        Creates a display node if missing (e.g. after clearPegs)."""
        if node is None:
            return
        dn = node.GetDisplayNode()
        if dn is None:
            node.CreateDefaultDisplayNodes()
            dn = node.GetDisplayNode()
            if dn is None:
                return
        dn.SetVisibility(True)
        try:
            dn.SetSliceViewVisibility(True)
        except AttributeError:
            try:
                dn.SetVisibility2D(True)
            except AttributeError:
                pass
        if glyph_scale is not None:
            dn.SetGlyphScale(glyph_scale)
        slicer.util.forceRenderAllViews()

    def _jump_slice_views_to(self, node, pointIndex=0):
        """Jump the 2D slice viewers to intersect at a given node's location."""
        if node is None:
            return
        try:
            if node.IsA("vtkMRMLMarkupsNode"):
                if node.GetNumberOfControlPoints() == 0:
                    return
                idx = max(0, min(pointIndex,
                                 node.GetNumberOfControlPoints() - 1))
                slicer.modules.markups.logic().JumpSlicesToNthPointInMarkup(
                    node.GetID(), idx)
            elif node.IsA("vtkMRMLModelNode"):
                b = [0.0] * 6
                node.GetBounds(b)
                center = [(b[i * 2] + b[i * 2 + 1]) / 2.0 for i in range(3)]
                slicer.modules.markups.logic().JumpSlicesToLocation(
                    center[0], center[1], center[2], True)
        except Exception as e:
            print(f"Jump failed: {e}")

    def _connect_subject_hierarchy_jump(self):
        """Hook SH selection → slice-view jump."""
        try:
            shWidget = slicer.util.findChild(
                slicer.util.mainWindow(), "SubjectHierarchyTreeView")
            if shWidget is None:
                print("[FSTT] Subject Hierarchy widget not found; "
                      "slice-jump-on-select disabled.")
                return
            shWidget.connect("currentItemChanged(vtkIdType)",
                             self._on_subject_hierarchy_selection)
        except Exception as e:
            print(f"[FSTT] Could not connect SH jump: {e}")

    def _on_subject_hierarchy_selection(self, itemID):
        sh = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(
            slicer.mrmlScene)
        node = sh.GetItemDataNode(itemID)
        if node is None:
            return
        name = node.GetName() or ""
        name_lower = name.lower()
        if not (name.startswith("peg_")
                or "softtissue" in name_lower
                or "landmark" in name_lower):
            return
        self._jump_slice_views_to(node, 0)

        # ----- Drag-to-rotate (Refine step) -----

    def _mutate_cylinder_polydata(self, modelNode, startPoint, endPoint, radius):
        """Update an existing cylinder model's polydata in place.
        No scene-node creation/removal — safe to call 30×/sec during a drag."""
        if modelNode is None:
            return False
        direction = endPoint - startPoint
        length = np.linalg.norm(direction)
        if length < 1e-4:
            return False
        direction = direction / length

        src = vtk.vtkCylinderSource()
        src.SetRadius(radius)
        src.SetHeight(length)
        src.SetResolution(20)
        src.CappingOn()
        src.Update()

        axis = np.array([0.0, 1.0, 0.0])
        rotAxis = np.cross(axis, direction)
        rotMag = np.linalg.norm(rotAxis)
        tr = vtk.vtkTransform()
        tr.Translate(startPoint)
        if rotMag > 1e-4:
            rotAxis = rotAxis / rotMag
            angle = np.arccos(np.clip(np.dot(axis, direction), -1.0, 1.0))
            tr.RotateWXYZ(np.degrees(angle), rotAxis[0], rotAxis[1], rotAxis[2])
        elif np.dot(axis, direction) < 0:
            tr.RotateWXYZ(180, 1, 0, 0)
        tr.Translate(0, length / 2.0, 0)

        tf = vtk.vtkTransformPolyDataFilter()
        tf.SetInputConnection(src.GetOutputPort())
        tf.SetTransform(tr)
        tf.Update()

        existing = modelNode.GetPolyData()
        if existing is None:
            modelNode.SetAndObservePolyData(tf.GetOutput())
        else:
            existing.DeepCopy(tf.GetOutput())
            existing.Modified()
        return True

    def _refresh_refine_endpoint_cache(self):
        """Snapshot current soft-tissue endpoint positions for change detection."""
        self._refineEndpointCache = {}
        node = self.meanSoftTissueLandmarks
        if node is None:
            return
        for i in range(node.GetNumberOfControlPoints()):
            lbl = node.GetNthControlPointLabel(i)
            peg_label = lbl.rstrip("'")
            pos = np.zeros(3)
            node.GetNthControlPointPositionWorld(i, pos)
            self._refineEndpointCache[peg_label] = pos

    def _attach_refine_drag_observer(self):
        """Attach the PointModifiedEvent observer that drives drag-to-rotate.
        Detaches any previous observer first to avoid double-firing."""
        self._detach_refine_drag_observer()
        if self.meanSoftTissueLandmarks is None:
            return
        self._refineEndpointObserverTag = (
            self.meanSoftTissueLandmarks.AddObserver(
                slicer.vtkMRMLMarkupsNode.PointModifiedEvent,
                self._on_soft_tissue_point_modified,
            )
        )
        self._refineDragInProgress = False
        self._refresh_refine_endpoint_cache()
        print(f"[FSTT] Drag observer attached "
              f"(tag={self._refineEndpointObserverTag})")

    def _detach_refine_drag_observer(self):
        """Remove the observer. Safe to call at any time."""
        tag = getattr(self, "_refineEndpointObserverTag", None)
        if tag is not None and self.meanSoftTissueLandmarks is not None:
            try:
                self.meanSoftTissueLandmarks.RemoveObserver(tag)
            except Exception:
                pass
        self._refineEndpointObserverTag = None

    def _on_soft_tissue_point_modified(self, caller, event):
        """Fires on every mouse-move while dragging an endpoint.
        1) Find which endpoint moved.
        2) Snap it back onto the length-preserving sphere.
        3) Update the peg cylinder, line, and SD endpoints live."""
        if getattr(self, "_refineDragInProgress", False):
            return
        node = self.meanSoftTissueLandmarks
        if node is None:
            return

        # Find the changed endpoint
        changed_i = -1
        changed_label = None
        for i in range(node.GetNumberOfControlPoints()):
            lbl = node.GetNthControlPointLabel(i)
            peg_label = lbl.rstrip("'")
            if peg_label not in self._refineEndpointCache:
                continue
            cur = np.zeros(3)
            node.GetNthControlPointPositionWorld(i, cur)
            cached = self._refineEndpointCache[peg_label]
            if np.linalg.norm(cur - cached) > 0.01:
                changed_i = i
                changed_label = peg_label
                break
        if changed_i < 0 or changed_label is None:
            return

        anchor = self._get_landmark_pos(changed_label)
        if anchor is None:
            return
        length = self.pegLengthData.get(changed_label)
        if length is None or length < 1e-4:
            return

        cur = np.zeros(3)
        node.GetNthControlPointPositionWorld(changed_i, cur)
        diff = cur - anchor
        mag = np.linalg.norm(diff)

        if mag < 0.5:
            # User dragged too close to anchor — reset to last valid position
            self._refineDragInProgress = True
            try:
                node.SetNthControlPointPositionWorld(
                    changed_i, self._refineEndpointCache[changed_label])
            finally:
                self._refineDragInProgress = False
            return

        direction = diff / mag
        snapped = anchor + direction * length

        self._refineDragInProgress = True
        try:
            node.SetNthControlPointPositionWorld(changed_i, snapped)
        finally:
            self._refineDragInProgress = False

        self._refineEndpointCache[changed_label] = snapped

        # Persist as a manual direction
        self.pegManualDir[changed_label] = direction
        self.pegRefined.add(changed_label)
        self._mark_refine_row_touched(changed_label)

        # Update cylinder / line / SD endpoints live
        self._redraw_peg_live(changed_label, anchor, direction, length)

        try:
            self.step5_5StatusLabel.setText(
                f"Status: {changed_label} rotated manually. "
                f"Length preserved at {length:.1f} mm. "
                f"Click 'Apply Changes' to confirm.")
        except Exception:
            pass

    def _redraw_peg_live(self, label, anchor, direction, length):
        """Update all visual components of one peg after a drag.
        Mutates polydata in place — no scene-node churn."""
        radius = self.pegRadiusSpinBox.value
        end_pt = anchor + direction * length

        mean_model = self.pegModels.get(label)
        if mean_model is not None:
            self._mutate_cylinder_polydata(mean_model, anchor, end_pt, radius)

        line = self.pegLines.get(label)
        if line is not None and line.GetNumberOfControlPoints() >= 2:
            line.SetNthControlPointPositionWorld(0, anchor)
            line.SetNthControlPointPositionWorld(1, end_pt)

        sd = self.defaultFSTT.get(label, {}).get("sd", 0.0)
        for suffix, s_len in [("-SD", max(0.1, length - sd)),
                              ("+SD", length + sd)]:
            if suffix not in self.sdPegModels:
                continue
            sd_model = self.sdPegModels[suffix].get(label)
            sd_end = anchor + direction * s_len
            if sd_model is not None:
                self._mutate_cylinder_polydata(sd_model, anchor, sd_end, radius)
            sd_line = self.sdPegLines.get(suffix, {}).get(label)
            if sd_line is not None and sd_line.GetNumberOfControlPoints() >= 2:
                sd_line.SetNthControlPointPositionWorld(0, anchor)
                sd_line.SetNthControlPointPositionWorld(1, sd_end)
            container = (self.minSDSoftTissueLandmarks if suffix == "-SD"
                         else self.maxSDSoftTissueLandmarks)
            if container is not None:
                self._update_landmark_position(
                    container, f"{label}'_{suffix}", sd_end)

    def _attach_model_click_handler(self, modelNode, label):
        """Attach a click handler so clicking this cylinder jumps the
        slice views to the corresponding landmark."""
        try:
            modelNode.SetAttribute("FSTT_landmark_label", label)
            dn = modelNode.GetDisplayNode()
            if dn is not None:
                dn.AddObserver(
                    vtk.vtkCommand.PickEvent,
                    lambda caller, event: self._on_peg_model_picked(modelNode)
                )
        except Exception as e:
            print(f"[FSTT] Could not attach click handler: {e}")

    def _on_peg_model_picked(self, modelNode):
        """When a peg cylinder is clicked, jump slices to its start point
        (the hard-tissue landmark)."""
        label = modelNode.GetAttribute("FSTT_landmark_label")
        if not label:
            return
        pos = self._get_landmark_pos(label)
        if pos is None:
            return
        try:
            slicer.modules.markups.logic().JumpSlicesToLocation(
                pos[0], pos[1], pos[2], True)
            self.step4StatusLabel.setText(
                f"Status: Jumped to {label} (origin at "
                f"{pos[0]:.1f}, {pos[1]:.1f}, {pos[2]:.1f})."
            )
        except Exception as e:
            print(f"Jump failed: {e}")

    def _progress_start(self, total, label="Preparing..."):
        self.progressGroup.setVisible(True)
        self.progressBar.setRange(0, max(total, 1))
        self.progressBar.setValue(0)
        self.progressBar.setFormat("%p% (%v/%m)")
        self.progressDetailLabel.setText(label)
        self.generatePegsButton.setEnabled(False)
        slicer.app.processEvents()

    def _progress_step(self, i, total, label=""):
        self.progressBar.setValue(i)
        if label:
            self.progressDetailLabel.setText(f"{label} ({i}/{total})")
        slicer.app.processEvents()   # force a repaint

    def _progress_finish(self, label=""):
        self.progressBar.setValue(self.progressBar.maximum)
        if label:
            self.progressDetailLabel.setText(label)
        self.generatePegsButton.setEnabled(True)
        slicer.app.processEvents()
        # leave the bar visible with 100% — user can see the summary
        
    def _generatePegs(self, mode):
        self.step4StatusLabel.setText(f"Status: Generating pegs from {mode}...")
        slicer.app.processEvents()

        try:
            self.clearPegs()

            pegRadius = self.pegRadiusSpinBox.value
            showSD = self.showSDEndpointsCheckbox.isChecked()
            weight = self.perpendicularityWeightSlider.value / 100.0

            if mode == "model":
                centroid = self._getModelCentroid()
            else:
                centroid = self._getVolumeCentroid()
                boneThreshold = self.boneThresholdMinSpinBox.value

            self._createLandmarkContainers(showSD)

            numLandmarks = self.landmarksNode.GetNumberOfControlPoints()
            self.last_pca_flips = []
            self._progress_start(numLandmarks, "Starting...")

            created = 0
            skipped = []

            for i in range(numLandmarks):
                lmPos = np.zeros(3)
                self.landmarksNode.GetNthControlPointPositionWorld(i, lmPos)
                label = self.landmarksNode.GetNthControlPointLabel(i)

                # Update the progress bar BEFORE doing the slow work,
                # so the user sees the current landmark name.
                self._progress_step(i + 1, numLandmarks,
                                    f"Processing {label}")

                if label not in self.defaultFSTT:
                    skipped.append((label, "no FSTT data"))
                    continue

                if mode == "model":
                    normal = self._getModelSurfaceNormal(lmPos, centroid)
                else:
                    normal = self._getVolumeSurfaceNormal(lmPos, centroid, boneThreshold)

                # Change 5: record if the PCA sign fix corrected this landmark's normal
                if getattr(self, "_last_normal_was_flipped", False):
                    self.last_pca_flips.append(label)

                if normal is None:
                    skipped.append((label, "no normal"))
                    continue

                direction = self.getAnatomicalPegDirection(
                    label, lmPos, normal, centroid, base_weight=weight
                )
                if np.dot(direction, normal) < 0:
                    direction = normal

                mean = self.defaultFSTT[label]["mean"]
                sd = self.defaultFSTT[label]["sd"]

                lengths = {"Mean": mean}
                if showSD:
                    lengths["-SD"] = max(0.1, mean - sd)
                    lengths["+SD"] = mean + sd

                for suffix, length in lengths.items():
                    endPt = lmPos + direction * length
                    color, opacity, name, container, lineName = self._peg_style(suffix, label)

                    pegModel = self.createCylinder(lmPos, endPt, pegRadius, name, color, opacity)
                    if pegModel is None:
                        continue
                    self._set_markup_slice_visibility(pegModel, True, color)

                    softLabel = f"{label}'" if suffix == "Mean" else f"{label}'_{suffix}"
                    container.AddControlPoint(endPt, softLabel)
                    self._set_markup_slice_visibility(container, True)

                    line = slicer.mrmlScene.AddNewNodeByClass(
                        "vtkMRMLMarkupsLineNode", lineName
                    )
                    line.AddControlPoint(lmPos, label)
                    line.AddControlPoint(endPt, f"{label}'_{suffix}")
                    line.GetDisplayNode().SetSelectedColor(*color)
                    line.GetDisplayNode().SetLineThickness(2.0 if suffix == "Mean" else 1.0)
                    line.GetDisplayNode().SetVisibility(False)
                    self._set_markup_slice_visibility(line, True, color)

                    if suffix == "Mean":
                        self.pegModels[label] = pegModel
                        self.pegLines[label] = line
                        self.pegLengthData[label] = length
                        self._attach_model_click_handler(pegModel, label)
                        created += 1
                    else:
                        self.sdPegModels.setdefault(suffix, {})[label] = pegModel
                        self.sdPegLines.setdefault(suffix, {})[label] = line

            self._progress_step(numLandmarks, numLandmarks, "Organising scene...")
            self.organizePegsIntoFolders(showSD)
            self.visibilityControlsWidget.setVisible(True)

            msg = f"Status: Generated {created} pegs."
            if skipped:
                preview = ", ".join(l for l, _ in skipped[:3])
                more = "…" if len(skipped) > 3 else ""
                msg += f" Skipped {len(skipped)} ({preview}{more})."
            if self.last_pca_flips:
                msg += f"  PCA corrected: {', '.join(self.last_pca_flips[:5])}"
                if len(self.last_pca_flips) > 5:
                    msg += f" (+{len(self.last_pca_flips) - 5} more)"
                print(f"[FSTT] PCA sign fix applied to: {self.last_pca_flips}")

            self.step4StatusLabel.setText(msg)
            self._progress_finish(f"Done — {created} pegs generated.")
            self._refreshGate()
            slicer.util.showStatusMessage(f"Generated {created} pegs", 3000)

        except Exception as e:
            self.step4StatusLabel.setText(f"Status: Error: {e}")
            if hasattr(self, "progressGroup"):
                self.progressGroup.setVisible(False)
                self.generatePegsButton.setEnabled(True)
            slicer.util.errorDisplay(f"Peg generation failed: {e}")
            import traceback; traceback.print_exc()

    def _peg_style(self, suffix, label):
        if suffix == "Mean":
            return ((1.0, 0.6, 0.2), 0.85, f"peg_{label}_Mean",
                    self.meanSoftTissueLandmarks, f"peg_line_{label}")
        if suffix == "-SD":
            return ((0.3, 0.6, 1.0), 0.5, f"peg_{label}_MinSD",
                    self.minSDSoftTissueLandmarks, f"peg_line_{label}_MinSD")
        return ((1.0, 0.3, 0.3), 0.5, f"peg_{label}_MaxSD",
                self.maxSDSoftTissueLandmarks, f"peg_line_{label}_MaxSD")

    def _createLandmarkContainers(self, showSD):
        self.meanSoftTissueLandmarks = slicer.mrmlScene.AddNewNodeByClass(
            "vtkMRMLMarkupsFiducialNode", "Mean_SoftTissue_Landmarks"
        )
        self.meanSoftTissueLandmarks.CreateDefaultDisplayNodes()
        self.meanSoftTissueLandmarks.GetDisplayNode().SetSelectedColor(1.0, 0.6, 0.2)
        self.meanSoftTissueLandmarks.GetDisplayNode().SetGlyphScale(2.5)

        self.minSDSoftTissueLandmarks = None
        self.maxSDSoftTissueLandmarks = None
        if showSD:
            self.minSDSoftTissueLandmarks = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLMarkupsFiducialNode", "MinSD_SoftTissue_Landmarks"
            )
            self.minSDSoftTissueLandmarks.CreateDefaultDisplayNodes()
            self.minSDSoftTissueLandmarks.GetDisplayNode().SetSelectedColor(0.3, 0.6, 1.0)
            self.minSDSoftTissueLandmarks.GetDisplayNode().SetGlyphScale(2.0)
            self.maxSDSoftTissueLandmarks = slicer.mrmlScene.AddNewNodeByClass(
                "vtkMRMLMarkupsFiducialNode", "MaxSD_SoftTissue_Landmarks"
            )
            self.maxSDSoftTissueLandmarks.CreateDefaultDisplayNodes()
            self.maxSDSoftTissueLandmarks.GetDisplayNode().SetSelectedColor(1.0, 0.3, 0.3)
            self.maxSDSoftTissueLandmarks.GetDisplayNode().SetGlyphScale(2.0)    

    def organizePegsIntoFolders(self, showSD):
        sh = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        existing = sh.GetItemByName("FSTT_Pegs_And_Landmarks")
        if existing:
            sh.RemoveItem(existing)

        root = sh.CreateFolderItem(sh.GetSceneItemID(), "FSTT_Pegs_And_Landmarks")
        cylRoot = sh.CreateFolderItem(root, "Cylinders")
        lineRoot = sh.CreateFolderItem(root, "FSTT_Lines")
        lmRoot = sh.CreateFolderItem(root, "Soft_Tissue_Landmarks")

        meanCyl = sh.CreateFolderItem(cylRoot, "Mean_Cylinders")
        for model in self.pegModels.values():
            if model is None:
                continue
            itemID = sh.GetItemByDataNode(model)
            if itemID > 0:
                sh.SetItemParent(itemID, meanCyl)

        meanLines = sh.CreateFolderItem(lineRoot, "Mean_Lines")
        for line in self.pegLines.values():
            if line is None:
                continue
            itemID = sh.GetItemByDataNode(line)
            if itemID > 0:
                sh.SetItemParent(itemID, meanLines)
            dn = line.GetDisplayNode()
            if dn is not None:
                dn.SetVisibility(False)

        if showSD:
            for suffix, folder in [("-SD", "MinSD_Cylinders"), ("+SD", "MaxSD_Cylinders")]:
                f = sh.CreateFolderItem(cylRoot, folder)
                for model in self.sdPegModels.get(suffix, {}).values():
                    if model is None:
                        continue
                    itemID = sh.GetItemByDataNode(model)
                    if itemID > 0:
                        sh.SetItemParent(itemID, f)
            for suffix, folder in [("-SD", "MinSD_Lines"), ("+SD", "MaxSD_Lines")]:
                f = sh.CreateFolderItem(lineRoot, folder)
                for line in self.sdPegLines.get(suffix, {}).values():
                    if line is None:
                        continue
                    itemID = sh.GetItemByDataNode(line)
                    if itemID > 0:
                        sh.SetItemParent(itemID, f)
                    dn = line.GetDisplayNode()
                    if dn is not None:
                        dn.SetVisibility(False)

        # Mean soft-tissue landmarks container
        if self.meanSoftTissueLandmarks is not None:
            itemID = sh.GetItemByDataNode(self.meanSoftTissueLandmarks)
            if itemID > 0:
                sh.SetItemParent(itemID, lmRoot)
            dn = self.meanSoftTissueLandmarks.GetDisplayNode()
            if dn is not None:
                dn.SetVisibility(True)

        # SD soft-tissue landmark containers
        if showSD:
            for attr in ("minSDSoftTissueLandmarks", "maxSDSoftTissueLandmarks"):
                node = getattr(self, attr, None)
                if node is None:
                    continue
                itemID = sh.GetItemByDataNode(node)
                if itemID > 0:
                    sh.SetItemParent(itemID, lmRoot)
                dn = node.GetDisplayNode()
                if dn is not None:
                    dn.SetVisibility(False)

    def createCylinder(self, startPoint, endPoint, radius, label, color=(1.0, 0.6, 0.2), opacity=0.85):
        direction = endPoint - startPoint
        length = np.linalg.norm(direction)
        if length < 1e-4:
            return None
        direction = direction / length

        src = vtk.vtkCylinderSource()
        src.SetRadius(radius)
        src.SetHeight(length)
        src.SetResolution(20)
        src.CappingOn()
        src.Update()

        axis = np.array([0.0, 1.0, 0.0])
        rotAxis = np.cross(axis, direction)
        rotMag = np.linalg.norm(rotAxis)
        tr = vtk.vtkTransform()
        tr.Translate(startPoint)
        if rotMag > 1e-4:
            rotAxis = rotAxis / rotMag
            angle = np.arccos(np.clip(np.dot(axis, direction), -1.0, 1.0))
            tr.RotateWXYZ(np.degrees(angle), rotAxis[0], rotAxis[1], rotAxis[2])
        elif np.dot(axis, direction) < 0:
            tr.RotateWXYZ(180, 1, 0, 0)
        tr.Translate(0, length / 2.0, 0)

        tf = vtk.vtkTransformPolyDataFilter()
        tf.SetInputConnection(src.GetOutputPort())
        tf.SetTransform(tr)
        tf.Update()

        model = slicer.mrmlScene.AddNewNodeByClass("vtkMRMLModelNode", label)
        model.SetAndObservePolyData(tf.GetOutput())
        if not model.GetDisplayNode():
            model.CreateDefaultDisplayNodes()
        dn = model.GetDisplayNode()
        dn.SetColor(*color)
        dn.SetOpacity(opacity)
        dn.SetVisibility(True)
        return model

    def clearPegs(self):
        for model in self.pegModels.values():
            if model:
                slicer.mrmlScene.RemoveNode(model)
        for line in self.pegLines.values():
            if line:
                slicer.mrmlScene.RemoveNode(line)
        for suffix, models in self.sdPegModels.items():
            for model in models.values():
                if model:
                    slicer.mrmlScene.RemoveNode(model)
        for suffix, lines in self.sdPegLines.items():
            for line in lines.values():
                if line:
                    slicer.mrmlScene.RemoveNode(line)

        for attr in ("meanSoftTissueLandmarks", "minSDSoftTissueLandmarks",
                     "maxSDSoftTissueLandmarks"):
            node = getattr(self, attr, None)
            if node:
                slicer.mrmlScene.RemoveNode(node)
            setattr(self, attr, None)

        sh = slicer.vtkMRMLSubjectHierarchyNode.GetSubjectHierarchyNode(slicer.mrmlScene)
        folder = sh.GetItemByName("FSTT_Pegs_And_Landmarks")
        if folder:
            sh.RemoveItem(folder)

        self.pegModels = {}
        self.pegLines = {}
        self.pegLengthData = {}
        self.sdPegModels = {}
        self.sdPegLines = {}

    # ================================================================
    # STEP — ADJUST PEGS
    # ================================================================

    def createStep5_AdjustPegs(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step 5: Adjust FSTT Cylinder Lengths")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "Adjust FSTT per landmark within ± SD. Click 'Update' to apply."
        )
        desc.setWordWrap(True)
        layout.addWidget(desc)
        # ---- Layout helper ----
        layoutBtn = qt.QPushButton("🖥 Switch to MPR Layout")
        layoutBtn.setToolTip("Switch to a 2D Multi-Planar Reconstruction layout to inspect pegs in Axial/Coronal/Sagittal views.")
        layoutBtn.clicked.connect(self._set_mpr_layout)
        layout.addWidget(layoutBtn, 0, qt.Qt.AlignLeft)
        # ---- end layout helper ----

        # ---- Filter row ----

        scroll = qt.QScrollArea()
        scroll.setWidgetResizable(True)
        scroll.setMinimumHeight(400)
        content = qt.QWidget()
        self._adjustLayout = qt.QVBoxLayout(content)
        self._adjustLayout.setSpacing(8)
        self._adjustLayout.setContentsMargins(5, 5, 5, 5)

        self.pegSliders = {}
        self.pegSpinBoxes = {}
        self.pegLabels = {}

        mids, lats = [], []
        for label in sorted(self.defaultFSTT.keys()):
            (lats if label[-1] in ("L", "R") else mids).append(label)

        self._adjustLayout.addWidget(qt.QLabel("<b>Midline</b>"))
        for label in mids:
            self.createLandmarkSlider(label, self._adjustLayout)

        self._adjustLayout.addWidget(qt.QLabel("<b>Bilateral</b>"))
        for label in lats:
            self.createLandmarkSlider(label, self._adjustLayout)

        self._adjustLayout.addStretch()
        scroll.setWidget(content)
        layout.addWidget(scroll)

        btnRow = qt.QHBoxLayout()
        for txt, fn in [
            ("Reset All to Mean", self.onResetAllToMean),
            ("All to Mean − SD", self.onSetAllToMin),
            ("All to Mean + SD", self.onSetAllToMax),
        ]:
            b = qt.QPushButton(txt)
            b.clicked.connect(fn)
            btnRow.addWidget(b)
        layout.addLayout(btnRow)

        self.updatePegsButton = qt.QPushButton("Update FSTT Adjustments")
        self.updatePegsButton.setStyleSheet(
            "background-color: #28a745; color: white; font-weight: bold; padding: 10px;"
        )
        self.updatePegsButton.clicked.connect(self.onUpdateAllPegs)
        layout.addWidget(self.updatePegsButton, 0, qt.Qt.AlignHCenter)

        self.step5StatusLabel = qt.QLabel("Status: Adjust values, then click 'Update'.")
        self.step5StatusLabel.setWordWrap(True)
        layout.addWidget(self.step5StatusLabel)
        layout.addStretch(1)
        return widget

    def createLandmarkSlider(self, label, parentLayout):
        if label not in self.defaultFSTT:
            return
        mean = self.defaultFSTT[label]["mean"]
        sd = self.defaultFSTT[label]["sd"]
        lo, hi = mean - sd, mean + sd

        w = qt.QWidget()
        h = qt.QHBoxLayout(w)
        h.setContentsMargins(0, 4, 0, 4)
        h.setSpacing(8)

        name = qt.QLabel(f"<b>{label}</b>")
        name.setFixedWidth(100)
        h.addWidget(name)

        h.addWidget(qt.QLabel(f"{lo:.1f}"))

        slider = qt.QSlider(qt.Qt.Horizontal)
        slider.setRange(int(lo * 10), int(hi * 10))
        slider.setValue(int(mean * 10))
        slider.setMinimumWidth(200)
        slider.valueChanged.connect(lambda v, l=label: self.onSliderChanged(l, v))
        self.pegSliders[label] = slider
        h.addWidget(slider)

        h.addWidget(qt.QLabel(f"{hi:.1f}"))

        sb = qt.QDoubleSpinBox()
        sb.setRange(lo, hi)
        sb.setValue(mean)
        sb.setSuffix(" mm")
        sb.setDecimals(1)
        sb.setSingleStep(0.1)
        sb.setFixedWidth(80)
        sb.valueChanged.connect(lambda v, l=label: self.onSpinBoxChanged(l, v))
        self.pegSpinBoxes[label] = sb
        h.addWidget(sb)

        parentLayout.addWidget(w)

    def onSliderChanged(self, label, value):
        if label in self.pegSpinBoxes:
            sb = self.pegSpinBoxes[label]
            sb.blockSignals(True)
            sb.setValue(value / 10.0)
            sb.blockSignals(False)

    def onSpinBoxChanged(self, label, value):
        if label in self.pegSliders:
            sl = self.pegSliders[label]
            sl.blockSignals(True)
            sl.setValue(int(value * 10))
            sl.blockSignals(False)

    def _refreshAdjustmentPanel(self):
        if not self.landmarksNode:
            return
        for label, sl in self.pegSliders.items():
            present = self._get_landmark_pos(label) is not None
            sl.setEnabled(present)
            self.pegSpinBoxes[label].setEnabled(present)

    def onResetAllToMean(self):
        for label in self.pegSliders:
            m = self.defaultFSTT[label]["mean"]
            self.pegSliders[label].setValue(int(m * 10))
            self.pegSpinBoxes[label].setValue(m)
        self.step5StatusLabel.setText("Status: Reset to mean. Click 'Update'.")

    def onSetAllToMin(self):
        for label in self.pegSliders:
            v = self.defaultFSTT[label]["mean"] - self.defaultFSTT[label]["sd"]
            self.pegSliders[label].setValue(int(v * 10))
            self.pegSpinBoxes[label].setValue(v)
        self.step5StatusLabel.setText("Status: Set to Mean − SD. Click 'Update'.")

    def onSetAllToMax(self):
        for label in self.pegSliders:
            v = self.defaultFSTT[label]["mean"] + self.defaultFSTT[label]["sd"]
            self.pegSliders[label].setValue(int(v * 10))
            self.pegSpinBoxes[label].setValue(v)
        self.step5StatusLabel.setText("Status: Set to Mean + SD. Click 'Update'.")

    def onUpdateAllPegs(self):
        if not self.pegModels:
            slicer.util.warningDisplay("Generate pegs first (Step 4).")
            return

        try:
            showSD = self.showSDEndpointsCheckbox.isChecked()
            radius = self.pegRadiusSpinBox.value
            updated = 0

            for label in list(self.pegModels.keys()):
                if label not in self.pegSpinBoxes:
                    continue
                newLen = self.pegSpinBoxes[label].value

                line = self.pegLines.get(label)
                if line is None or line.GetNumberOfControlPoints() < 2:
                    continue

                start = np.zeros(3)
                oldEnd = np.zeros(3)
                line.GetNthControlPointPositionWorld(0, start)
                line.GetNthControlPointPositionWorld(1, oldEnd)

                dirv = oldEnd - start
                oldLen = np.linalg.norm(dirv)
                if oldLen < 1e-4:
                    continue
                dirv = dirv / oldLen
                newEnd = start + dirv * newLen

                # Replace mean cylinder
                oldModel = self.pegModels[label]
                if oldModel:
                    slicer.mrmlScene.RemoveNode(oldModel)
                newModel = self.createCylinder(start, newEnd, radius,
                                               f"peg_{label}_Mean",
                                               (1.0, 0.6, 0.2), 0.85)
                if newModel:
                    self.pegModels[label] = newModel

                line.SetNthControlPointPositionWorld(1, newEnd)
                line.SetNthControlPointLabel(1, f"{label}'_Mean")

                self._update_landmark_position(self.meanSoftTissueLandmarks,
                                               f"{label}'", newEnd)
                self.pegLengthData[label] = newLen
                updated += 1

                if showSD:
                    sd = self.defaultFSTT[label]["sd"]
                    for suffix, ln in [("-SD", max(0.1, newLen - sd)),
                                       ("+SD", newLen + sd)]:
                        e = start + dirv * ln
                        container = (self.minSDSoftTissueLandmarks if suffix == "-SD"
                                     else self.maxSDSoftTissueLandmarks)
                        color = (0.3, 0.6, 1.0) if suffix == "-SD" else (1.0, 0.3, 0.3)
                        tag = "MinSD" if suffix == "-SD" else "MaxSD"

                        old = self.sdPegModels.get(suffix, {}).get(label)
                        if old:
                            slicer.mrmlScene.RemoveNode(old)
                        newSD = self.createCylinder(start, e, radius,
                                                     f"peg_{label}_{tag}",
                                                     color, 0.5)
                        if newSD:
                            self.sdPegModels.setdefault(suffix, {})[label] = newSD

                        sdLine = self.sdPegLines.get(suffix, {}).get(label)
                        if sdLine and sdLine.GetNumberOfControlPoints() >= 2:
                            sdLine.SetNthControlPointPositionWorld(1, e)

                        self._update_landmark_position(container,
                                                       f"{label}'_{suffix}", e)

            self.organizePegsIntoFolders(showSD)
            self.step5StatusLabel.setText(f"Status: Updated {updated} pegs.")
            slicer.util.showStatusMessage(f"Updated {updated} pegs", 3000)
        except Exception as e:
            self.step5StatusLabel.setText(f"Status: Error: {e}")
            slicer.util.errorDisplay(f"Update failed: {e}")
            import traceback; traceback.print_exc()

    # ================================================================
    # VISIBILITY
    # ================================================================

    def setVisibility(self, objectType, category, visible):
        try:
            if objectType == "cylinders":
                all_models = {}
                all_models.update(self.pegModels)
                for suffix, models in self.sdPegModels.items():
                    for l, m in models.items():
                        all_models[f"{suffix}:{l}"] = m

                for key, model in all_models.items():
                    if model is None or not model.GetDisplayNode():
                        continue
                    is_mean = ":" not in key
                    is_sd = not is_mean
                    if category == "all":
                        model.GetDisplayNode().SetVisibility(visible)
                    elif category == "mean" and is_mean:
                        model.GetDisplayNode().SetVisibility(visible)
                    elif category == "sd" and is_sd:
                        model.GetDisplayNode().SetVisibility(visible)

            elif objectType == "lines":
                all_lines = {}
                all_lines.update(self.pegLines)
                for suffix, lines in self.sdPegLines.items():
                    for l, n in lines.items():
                        all_lines[f"{suffix}:{l}"] = n
                for key, line in all_lines.items():
                    if line is None or not line.GetDisplayNode():
                        continue
                    is_mean = ":" not in key
                    is_sd = not is_mean
                    if category == "all":
                        line.GetDisplayNode().SetVisibility(visible)
                    elif category == "mean" and is_mean:
                        line.GetDisplayNode().SetVisibility(visible)
                    elif category == "sd" and is_sd:
                        line.GetDisplayNode().SetVisibility(visible)

            elif objectType == "landmarks":
                def _set(node, on):
                    if node and node.GetDisplayNode():
                        node.GetDisplayNode().SetVisibility(on)
                if category == "all":
                    _set(self.meanSoftTissueLandmarks, visible)
                    _set(self.minSDSoftTissueLandmarks, visible)
                    _set(self.maxSDSoftTissueLandmarks, visible)
                elif category == "mean":
                    _set(self.meanSoftTissueLandmarks, visible)
                elif category == "sd":
                    _set(self.minSDSoftTissueLandmarks, visible)
                    _set(self.maxSDSoftTissueLandmarks, visible)

            slicer.util.showStatusMessage(
                f"{'Showing' if visible else 'Hiding'} {category} {objectType}", 2000
            )
        except Exception as e:
            print(f"Visibility error: {e}")
    def createStep5_5_RefinePegs(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(10)

        title = qt.QLabel("Step 6: Refine Peg Directions")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        desc = qt.QLabel(
            "<b>Fix peg directions one at a time.</b> Each row is one peg. "
            "Lengths are preserved — only direction changes.<br><br>"
            "For any peg that looks wrong, pick <i>one</i> of these two methods:<br>"
            "&nbsp;&nbsp;• <b>Drag the peg's endpoint</b> in any 2D or 3D view — "
            "grab the orange dot at the top of the cylinder and rotate it. "
            "The length stays the same; only the direction changes.<br>"
            "&nbsp;&nbsp;• <b>Bias slider</b> — drag to blend: "
            "<code>0</code> = purely anatomical direction, "
            "<code>100</code> = perpendicular to the bone surface.<br><br>"
            "Edited rows are marked <b>edited</b> in the last column and are "
            "protected from later bulk changes. "
            "Click <b>Apply Changes to Pegs</b> at the bottom to confirm."
        )        
        desc.setWordWrap(True)
        layout.addWidget(desc)

        # ---- Filter row ----
        filterRow = qt.QHBoxLayout()
        filterRow.addWidget(qt.QLabel("<b>Show:</b>"))
        self.refineFilterCombo = qt.QComboBox()
        self.refineFilterCombo.addItems(
            ["All pegs", "Only edited rows", "Only untouched rows"])
        self.refineFilterCombo.currentIndexChanged.connect(
            self._apply_refine_filter)
        filterRow.addWidget(self.refineFilterCombo)

        filterRow.addStretch(1)

        self.refineApplyGlobalButton = qt.QPushButton("↻ Reapply global bias to untouched")
        self.refineApplyGlobalButton.setToolTip(
            "Recompute pegs that you have not modified, using the global slider "
            "value from the Generate step. Ticked rows are preserved.")
        self.refineApplyGlobalButton.clicked.connect(self._on_refine_apply_global)
        filterRow.addWidget(self.refineApplyGlobalButton)
        layout.addLayout(filterRow)

        # ---- Scroll area with the per-peg table ----
        self.refineScroll = qt.QScrollArea()
        self.refineScroll.setWidgetResizable(True)
        self.refineScroll.setMinimumHeight(400)
        self.refineContainer = qt.QWidget()
        self.refineLayout = qt.QVBoxLayout(self.refineContainer)
        self.refineLayout.setSpacing(4)
        self.refineLayout.setContentsMargins(4, 4, 4, 4)

        # Header
        headerRow = qt.QHBoxLayout()
        for label, width in [
                ("Landmark", 90), ("Bias", 280), ("Actions", 220),
                ("Visible", 60), ("Touched", 60)]:
            lbl = qt.QLabel(f"<b>{label}</b>")
            lbl.setFixedWidth(width)
            headerRow.addWidget(lbl)
        headerRow.addStretch(1)
        self.refineLayout.addLayout(headerRow)

        self.refineScroll.setWidget(self.refineContainer)
        layout.addWidget(self.refineScroll)

        # ---- Commit row ----
        commitRow = qt.QHBoxLayout()
        self.refineCommitButton = qt.QPushButton(
            "Apply Changes to Pegs  (preview the new directions)")
        self.refineCommitButton.setStyleSheet(
            "background-color: #28a745; color: white; font-weight: bold; padding: 10px;")
        self.refineCommitButton.clicked.connect(self._on_refine_commit)
        commitRow.addWidget(self.refineCommitButton)

        self.refineResetButton = qt.QPushButton("↺ Reset All to Auto")
        self.refineResetButton.setToolTip(
            "Discard all manual overrides and re-bias everything to the global slider.")
        self.refineResetButton.clicked.connect(self._on_refine_reset_all)
        commitRow.addWidget(self.refineResetButton)
        layout.addLayout(commitRow)

        self.step5_5StatusLabel = qt.QLabel(
            "Status: Adjust per-peg bias or click 'Manual' to align to a target point, "
            "then click 'Apply Changes'.")
        self.step5_5StatusLabel.setWordWrap(True)
        layout.addWidget(self.step5_5StatusLabel)

        layout.addStretch(1)
        return widget

    # ================================================================
    # REFINE PEGS
    # ================================================================

    def _onEnterRefineStep(self):
        """Populate/refresh the refine step with the current pegs."""
        if not self.pegModels:
            self.step5_5StatusLabel.setText(
                "Status: ⚠️ No pegs yet. Generate cylinders first (Step 4).")
            return
        self._rebuild_refine_rows()
        # Bump glyph scale + force visibility so the endpoints are grabbable
        self._ensure_markup_visible(self.meanSoftTissueLandmarks, glyph_scale=2.0)
        self._ensure_markup_visible(self.minSDSoftTissueLandmarks, glyph_scale=2.0)
        self._ensure_markup_visible(self.maxSDSoftTissueLandmarks, glyph_scale=2.0)
        self._attach_refine_drag_observer()

    def _rebuild_refine_rows(self):
        """(Re)create one row of widgets per peg."""
        # Clear old rows (keep the header at index 0)
        while self.refineLayout.count() > 1:
            item = self.refineLayout.takeAt(1)
            w = item.widget()
            if w is not None:
                w.deleteLater()
            elif item.layout() is not None:
                self._clear_layout(item.layout())

        self.refineRows = {}
        defaultBias = self.perpendicularityWeightSlider.value

        for label in sorted(self.pegModels.keys()):
            self.pegBias.setdefault(label, defaultBias)
            self.pegManualDir.setdefault(label, None)
            self.refineRows[label] = self._build_refine_row(label)

        self._apply_refine_filter()

    def _clear_layout(self, layout):
        while layout.count():
            item = layout.takeAt(0)
            w = item.widget()
            if w is not None:
                w.deleteLater()
            elif item.layout() is not None:
                self._clear_layout(item.layout())

    def _build_refine_row(self, label):
        row_widget = qt.QWidget()
        h = qt.QHBoxLayout(row_widget)
        h.setContentsMargins(0, 2, 0, 2)
        h.setSpacing(6)

        # Name
        name = qt.QLabel(f"<b>{label}</b>")
        name.setFixedWidth(90)
        h.addWidget(name)

        # Bias slider
        slider = qt.QSlider(qt.Qt.Horizontal)
        slider.setRange(0, 100)
        slider.setValue(self.pegBias.get(label, 100))
        slider.setFixedWidth(200)
        slider.setToolTip("0 = anatomical, 100 = perpendicular (this peg only)")
        slider.valueChanged.connect(
            lambda v, l=label: self._on_refine_slider(l, v))
        h.addWidget(slider)

        bias_value = qt.QLabel(str(self.pegBias.get(label, 100)))
        bias_value.setFixedWidth(30)
        h.addWidget(bias_value)

        # Actions
        jump_btn = qt.QPushButton("⌖")
        jump_btn.setFixedWidth(30)
        jump_btn.setToolTip("Jump slice views to this landmark")
        jump_btn.clicked.connect(
            lambda _, l=label: self._on_refine_jump(l))
        h.addWidget(jump_btn)


        auto_btn = qt.QPushButton("↺ Auto")
        auto_btn.clicked.connect(
            lambda _, l=label: self._on_refine_auto(l))
        h.addWidget(auto_btn)

        # Visibility checkbox
        vis = qt.QCheckBox()
        vis.setChecked(True)
        vis.toggled.connect(
            lambda checked, l=label: self._on_refine_visibility(l, checked))
        h.addWidget(vis)

        # Touched indicator — not clickable, just a status
        touched = qt.QLabel("—")
        touched.setFixedWidth(60)
        touched.setAlignment(qt.Qt.AlignCenter)
        touched.setStyleSheet("color: #999;")
        if label in self.pegRefined:
            touched.setText("edited")
            touched.setStyleSheet("color: #c47f00; font-weight: bold;")
        h.addWidget(touched)

        h.addStretch(1)

        self.refineLayout.addWidget(row_widget)

        return {
            "widget": row_widget,
            "slider": slider,
            "bias_value": bias_value,
            "vis": vis,
            "touched": touched,
        }

    def _on_refine_slider(self, label, value):
        self.pegBias[label] = value
        if label in self.refineRows:
            self.refineRows[label]["bias_value"].setText(str(value))
        self.pegManualDir[label] = None       # slider overrides manual
        self.pegRefined.add(label)
        self._mark_refine_row_touched(label)

    def _mark_refine_row_touched(self, label):
        if label in self.refineRows:
            lbl = self.refineRows[label]["touched"]
            lbl.setText("edited")
            lbl.setStyleSheet("color: #c47f00; font-weight: bold;")

    def _on_refine_jump(self, label):
        pos = self._get_landmark_pos(label)
        if pos is None:
            return
        try:
            slicer.modules.markups.logic().JumpSlicesToLocation(
                pos[0], pos[1], pos[2], True)
            self.step5_5StatusLabel.setText(
                f"Status: Jumped to {label}.")
        except Exception as e:
            print(f"Jump failed: {e}")

    
    def _on_refine_auto(self, label):
        self.pegManualDir[label] = None
        defaultBias = self.perpendicularityWeightSlider.value
        self.pegBias[label] = defaultBias
        self.pegRefined.discard(label)
        if label in self.refineRows:
            r = self.refineRows[label]
            r["slider"].blockSignals(True)
            r["slider"].setValue(defaultBias)
            r["slider"].blockSignals(False)
            r["bias_value"].setText(str(defaultBias))
            r["touched"].setText("—")
            r["touched"].setStyleSheet("color: #999;")
        self.step5_5StatusLabel.setText(f"Status: {label} reset to auto.")

    def _on_refine_visibility(self, label, checked):
        # Peg model
        m = self.pegModels.get(label)
        if m and m.GetDisplayNode():
            m.GetDisplayNode().SetVisibility(checked)
        # Peg line
        line = self.pegLines.get(label)
        if line and line.GetDisplayNode():
            line.GetDisplayNode().SetVisibility(checked)
        # SD models/lines
        for suffix in ("-SD", "+SD"):
            sdm = self.sdPegModels.get(suffix, {}).get(label)
            if sdm and sdm.GetDisplayNode():
                sdm.GetDisplayNode().SetVisibility(checked)
            sdl = self.sdPegLines.get(suffix, {}).get(label)
            if sdl and sdl.GetDisplayNode():
                sdl.GetDisplayNode().SetVisibility(checked)
        # Endpoint glyphs inside the mean/SD containers
        # (they share a container node, so we can't hide one glyph only —
        # but the row's peg model + line disappearing is enough visual signal)

    def _apply_refine_filter(self):
        mode = self.refineFilterCombo.currentIndex
        for label, r in self.refineRows.items():
            if mode == 0:            # all
                r["widget"].setVisible(True)
            elif mode == 1:          # only ticked (touched) rows
                r["widget"].setVisible(label in self.pegRefined)
            else:                    # untouched
                r["widget"].setVisible(label not in self.pegRefined)

    def _on_refine_apply_global(self):
        defaultBias = self.perpendicularityWeightSlider.value
        changed = 0
        for label in self.pegModels.keys():
            if label in self.pegRefined:
                continue
            self.pegBias[label] = defaultBias
            self.pegManualDir[label] = None
            if label in self.refineRows:
                r = self.refineRows[label]
                r["slider"].blockSignals(True)
                r["slider"].setValue(defaultBias)
                r["slider"].blockSignals(False)
                r["bias_value"].setText(str(defaultBias))
            changed += 1
        self.step5_5StatusLabel.setText(
            f"Status: Global bias reapplied to {changed} untouched pegs.")

    def _on_refine_reset_all(self):
        self.pegRefined.clear()
        self.pegManualDir.clear()
        self.pegBias.clear()
        self._rebuild_refine_rows()
        self.step5_5StatusLabel.setText(
            "Status: All overrides cleared. Click 'Apply Changes' to regenerate.")

    def _on_refine_commit(self):
        """Recompute the direction of every peg using per-peg bias or manual override.
        Lengths preserved. SD endpoints (if shown) update to match."""
        if not self.pegModels:
            self.step5_5StatusLabel.setText("Status: No pegs to update.")
            return
        try:
            showSD = self.showSDEndpointsCheckbox.isChecked()
            radius = self.pegRadiusSpinBox.value
            mode = "model" if not self.useVolumeMode else "volume"
            updated = 0

            for label, line in self.pegLines.items():
                if line is None or line.GetNumberOfControlPoints() < 2:
                    continue

                start = np.zeros(3)
                oldEnd = np.zeros(3)
                line.GetNthControlPointPositionWorld(0, start)
                line.GetNthControlPointPositionWorld(1, oldEnd)
                length = np.linalg.norm(oldEnd - start)
                if length < 1e-4:
                    continue

                new_dir = None
                manual = self.pegManualDir.get(label)
                if manual is not None:
                    new_dir = manual
                else:
                    # Recompute surface normal at the same landmark
                    if mode == "model":
                        centroid = self._getModelCentroid()
                        normal = self._getModelSurfaceNormal(start, centroid)
                    else:
                        centroid = self._getVolumeCentroid()
                        normal = self._getVolumeSurfaceNormal(
                            start, centroid,
                            self.boneThresholdMinSpinBox.value)
                    if normal is None:
                        continue
                    bias = self.pegBias.get(label, 100) / 100.0
                    new_dir = self.getAnatomicalPegDirection(
                        label, start, normal, centroid, base_weight=bias)
                    if np.dot(new_dir, normal) < 0:
                        new_dir = normal

                new_end = start + new_dir * length

                # Update peg model
                old_model = self.pegModels.get(label)
                if old_model:
                    slicer.mrmlScene.RemoveNode(old_model)
                new_model = self.createCylinder(
                    start, new_end, radius, f"peg_{label}_Mean",
                    (1.0, 0.6, 0.2), 0.85)
                if new_model:
                    self.pegModels[label] = new_model
                    self._set_markup_slice_visibility(new_model, True)
                    self._attach_model_click_handler(new_model, label)

                line.SetNthControlPointPositionWorld(1, new_end)
                self._update_landmark_position(
                    self.meanSoftTissueLandmarks, f"{label}'", new_end)

                # SD endpoints
                if showSD:
                    sd = self.defaultFSTT[label]["sd"]
                    for suffix, ln, color, tag, container in [
                            ("-SD", max(0.1, length - sd), (0.3, 0.6, 1.0),
                             "MinSD", self.minSDSoftTissueLandmarks),
                            ("+SD", length + sd, (1.0, 0.3, 0.3),
                             "MaxSD", self.maxSDSoftTissueLandmarks)]:
                        e = start + new_dir * ln
                        old = self.sdPegModels.get(suffix, {}).get(label)
                        if old:
                            slicer.mrmlScene.RemoveNode(old)
                        nm = self.createCylinder(
                            start, e, radius, f"peg_{label}_{tag}",
                            color, 0.5)
                        if nm:
                            self.sdPegModels.setdefault(suffix, {})[label] = nm
                        sdl = self.sdPegLines.get(suffix, {}).get(label)
                        if sdl and sdl.GetNumberOfControlPoints() >= 2:
                            sdl.SetNthControlPointPositionWorld(1, e)
                        if container:
                            self._update_landmark_position(
                                container, f"{label}'_{suffix}", e)
                updated += 1

            self.organizePegsIntoFolders(showSD)
            self._refresh_refine_endpoint_cache()
            self.step5_5StatusLabel.setText(
                f"Status: ✅ Updated {updated} pegs.")
            slicer.util.showStatusMessage(f"Refined {updated} pegs", 3000)
        except Exception as e:
            self.step5_5StatusLabel.setText(f"Status: ❌ {e}")
            slicer.util.errorDisplay(f"Refine failed: {e}")
            import traceback; traceback.print_exc()

    def _set_mpr_layout(self):
        """Switch to a standard MPR layout (Axial + Sagittal + Coronal + 3D)."""
        try:
            layoutManager = slicer.app.layoutManager()
            layoutManager.setLayout(
                slicer.vtkMRMLLayoutNode.SlicerLayoutFourUpView)
            slicer.util.showStatusMessage(
                "Switched to MPR (Four-Up) layout.", 2000)
        except Exception as e:
            print(f"Could not change layout: {e}")

   
    # ================================================================
    # STEP — EXPORT
    # ================================================================

    def createStep6_Export(self):
        widget = qt.QWidget()
        layout = qt.QVBoxLayout(widget)
        layout.setSpacing(15)

        title = qt.QLabel("Step 6: Export Models")
        title.setStyleSheet("font-weight: bold; font-size: 16px;")
        layout.addWidget(title)

        self.exportFormatComboBox = qt.QComboBox()
        self.exportFormatComboBox.addItems(["OBJ (.obj)", "STL (.stl)", "PLY (.ply)", "VTK (.vtk)"])
        layout.addWidget(qt.QLabel("Export Format:"))
        layout.addWidget(self.exportFormatComboBox)

        self.exportSurfaceCheckbox = qt.QCheckBox("Export Surface Model")
        self.exportSurfaceCheckbox.setChecked(True)
        layout.addWidget(self.exportSurfaceCheckbox)

        self.exportPegsCheckbox = qt.QCheckBox("Export Cylinders (incl. ± SD if shown)")
        self.exportPegsCheckbox.setChecked(True)
        layout.addWidget(self.exportPegsCheckbox)

        self.exportCombinedCheckbox = qt.QCheckBox("Export as Combined Model")
        self.exportCombinedCheckbox.setChecked(False)
        layout.addWidget(self.exportCombinedCheckbox)

        btnRow = qt.QHBoxLayout()
        self.exportButton = qt.QPushButton("Export Models")
        self.exportButton.setStyleSheet(
            "background-color: #007BFF; color: white; font-weight: bold; padding: 10px;"
        )
        self.exportButton.clicked.connect(self.onExport)
        btnRow.addWidget(self.exportButton)

        self.saveLengthsButton = qt.QPushButton("Save Lengths (JSON)")
        self.saveLengthsButton.setStyleSheet(
            "background-color: #6c757d; color: white; padding: 10px;"
        )
        self.saveLengthsButton.clicked.connect(self.onSaveLengths)
        btnRow.addWidget(self.saveLengthsButton)
        layout.addLayout(btnRow)

        self.step6StatusLabel = qt.QLabel("Status: Ready to export.")
        self.step6StatusLabel.setWordWrap(True)
        layout.addWidget(self.step6StatusLabel)

        self.finishButton = qt.QPushButton("Finish")
        self.finishButton.clicked.connect(self.onFinish)
        layout.addWidget(self.finishButton)

        layout.addStretch(1)
        return widget

    def onExport(self):
        outDir = qt.QFileDialog.getExistingDirectory(self, "Select Output Directory")
        if not outDir:
            return
        ext = [".obj", ".stl", ".ply", ".vtk"][self.exportFormatComboBox.currentIndex]

        def _peg_list():
            for m in self.pegModels.values():
                if m:
                    yield m
            for models in self.sdPegModels.values():
                for m in models.values():
                    if m:
                        yield m

        try:
            if self.exportCombinedCheckbox.isChecked():
                app = vtk.vtkAppendPolyData()
                if self.exportSurfaceCheckbox.isChecked() and self.surfaceModel:
                    app.AddInputData(self.surfaceModel.GetPolyData())
                if self.exportPegsCheckbox.isChecked():
                    for m in _peg_list():
                        app.AddInputData(m.GetPolyData())
                app.Update()
                out = os.path.join(outDir, f"combined_model{ext}")
                self.savePolyData(app.GetOutput(), out, ext)
                self.step6StatusLabel.setText(f"Status: Saved {out}")
            else:
                if self.exportSurfaceCheckbox.isChecked() and self.surfaceModel:
                    out = os.path.join(outDir, f"surface_model{ext}")
                    self.savePolyData(self.surfaceModel.GetPolyData(), out, ext)
                if self.exportPegsCheckbox.isChecked():
                    for m in _peg_list():
                        out = os.path.join(outDir, f"{m.GetName()}{ext}")
                        self.savePolyData(m.GetPolyData(), out, ext)
                self.step6StatusLabel.setText(f"Status: Exported to {outDir}")
            slicer.util.showStatusMessage("Export complete", 3000)
        except Exception as e:
            slicer.util.errorDisplay(f"Export failed: {e}")

    def savePolyData(self, polyData, path, ext):
        w = {".obj": vtk.vtkOBJWriter,
             ".stl": vtk.vtkSTLWriter,
             ".ply": vtk.vtkPLYWriter,
             ".vtk": vtk.vtkPolyDataWriter}[ext]()
        w.SetFileName(path)
        w.SetInputData(polyData)
        w.Write()

    def onSaveLengths(self):
        fileName, _ = qt.QFileDialog.getSaveFileName(
            self, "Save Peg Lengths", "", "JSON Files (*.json)"
        )
        if not fileName:
            return
        try:
            data = {}
            for label, length in self.pegLengthData.items():
                data[label] = {
                    "current_length": length,
                    "mean": self.defaultFSTT[label]["mean"],
                    "sd": self.defaultFSTT[label]["sd"],
                }
            with open(fileName, "w") as f:
                json.dump(data, f, indent=2)
            self.step6StatusLabel.setText(
                f"Status: Saved lengths to '{os.path.basename(fileName)}'."
            )
        except Exception as e:
            slicer.util.errorDisplay(f"Save failed: {e}")

    def _reconstruct_pegs_from_scene(self):
        """Rebuild self.pegModels / pegLines / pegLengthData / sdPegModels /
        sdPegLines and the landmark-container references from nodes that are
        already in the MRML scene.

        Needed because the Python dicts are per-instance.  When the script
        is re-run, or the scene is reloaded, the pegs are still in the scene
        but our dicts start empty — without this, the GUI thinks no pegs exist.
        """
        scene = slicer.mrmlScene

        # --- Landmark containers ---
        n = scene.GetFirstNodeByName("Mean_SoftTissue_Landmarks")
        if n and n.IsA("vtkMRMLMarkupsFiducialNode"):
            self.meanSoftTissueLandmarks = n
        n = scene.GetFirstNodeByName("MinSD_SoftTissue_Landmarks")
        if n and n.IsA("vtkMRMLMarkupsFiducialNode"):
            self.minSDSoftTissueLandmarks = n
        n = scene.GetFirstNodeByName("MaxSD_SoftTissue_Landmarks")
        if n and n.IsA("vtkMRMLMarkupsFiducialNode"):
            self.maxSDSoftTissueLandmarks = n

        # --- Cylinder models ---
        for node in slicer.util.getNodesByClass("vtkMRMLModelNode"):
            name = node.GetName()
            if not name.startswith("peg_"):
                continue
            if name.endswith("_Mean"):
                label = name[len("peg_"):-len("_Mean")]
                self.pegModels[label] = node
            elif name.endswith("_MinSD"):
                label = name[len("peg_"):-len("_MinSD")]
                self.sdPegModels.setdefault("-SD", {})[label] = node
            elif name.endswith("_MaxSD"):
                label = name[len("peg_"):-len("_MaxSD")]
                self.sdPegModels.setdefault("+SD", {})[label] = node

        # --- Peg lines ---
        for node in slicer.util.getNodesByClass("vtkMRMLMarkupsLineNode"):
            name = node.GetName()
            if not name.startswith("peg_line_"):
                continue
            if name.endswith("_MinSD"):
                label = name[len("peg_line_"):-len("_MinSD")]
                self.sdPegLines.setdefault("-SD", {})[label] = node
            elif name.endswith("_MaxSD"):
                label = name[len("peg_line_"):-len("_MaxSD")]
                self.sdPegLines.setdefault("+SD", {})[label] = node
            else:
                label = name[len("peg_line_"):]
                self.pegLines[label] = node

        # --- Recompute lengths from mean lines ---
        for label, line in self.pegLines.items():
            if line.GetNumberOfControlPoints() < 2:
                continue
            p0 = np.zeros(3); p1 = np.zeros(3)
            line.GetNthControlPointPositionWorld(0, p0)
            line.GetNthControlPointPositionWorld(1, p1)
            self.pegLengthData[label] = float(np.linalg.norm(p1 - p0))

        # --- Reattach click handlers ---
        for label, model in self.pegModels.items():
            self._attach_model_click_handler(model, label)

        # --- Show the visibility widget if we found anything ---
        if self.pegModels and hasattr(self, "visibilityControlsWidget"):
            self.visibilityControlsWidget.setVisible(True)

        if self.pegModels:
            print(f"[FSTT] Reconstructed {len(self.pegModels)} pegs from scene.")

    def syncWithScene(self):
        if not self.surfaceModel:
            node = slicer.util.getFirstNodeByName("Bone")
            if node:
                self.surfaceModel = node
        if not self.croppedVolume:
            for v in slicer.util.getNodesByClass("vtkMRMLScalarVolumeNode"):
                if "_cropped" in v.GetName():
                    self.croppedVolume = v
                    break
        if self.croppedVolume and not self.volumeNode:
            self.volumeNode = self.croppedVolume
        for name in ("FSTT Hard tissue", "FSTT_Hard_Tissue", "HardTissueLandmarks"):
            node = slicer.util.getFirstNodeByName(name)
            if node:
                self.landmarksNode = node
                break

        # Rebuild peg state from any peg nodes already in the scene
        self._reconstruct_pegs_from_scene()

        # Push cache → comboboxes so the UI shows what we found
        self._syncSelectorsFromCache()

    def onFinish(self):
        try:
            self.hide()
            qt.QTimer.singleShot(100, self.deleteLater)
            print("✅ FSTT Pegs GUI closed")
        except Exception as e:
            print(f"⚠️ Close error: {e}")


# ==================== ENTRY POINT ====================
try:
    existing = slicer.util.findChild(slicer.util.mainWindow(), "SoftTissueThicknessPegsGUI")
    if existing:
        existing.deleteLater()
except Exception:
    pass

gui = SoftTissueThicknessPegsGUI()
gui.show()

print("✅ FSTT Pegs GUI loaded")
print("🔧 Changes: geometric perpendicular (closest triangle / isosurface gradient),")
print("            dynamic workflow with functional Welcome checkboxes,")
print("            per-step validation gates, robust FHP label matching,")
print("            folder-safe peg updates, midline-derived lateral offsets.")
              
```


</details>




Landmark definitions are established based on the works of Caple and Stephan (2016)[^2], with additional cephalo- and capulometric pairs from Simpson and Stephan (2008)[^4]. Measurement values are from the 2023 published t-tables by Hona and Stephan (2024)[^3]. 

## Hard tissue (Capulometric) Landmarks

| Label | Full Name | Description | Side |
|-------|-----------|-------------|------|
| op | Opisthocranion | Most posterior median point of the occipital bone, instrumentally determined as the greatest chord length from g. Usually above the external occipital protuberance | Midline |
| v | Vertex | Most superior point of the skull | Midline |
| g | Glabella | Most projecting anterior median point on lower edge of the frontal bone, on the brow ridge, in between the superciliary arches and above the nasal root. In adults, glabella usually represents the most anterior point of the frontal bone | Midline |
| n | Nasion | Intersection of the nasofrontal sutures in the median plane | Midline |
| mn | Midnasale | Point on internasal suture midway between nasion and rhinion | Midline |
| rhi | Rhinion | Most rostral (end) point on the internasal suture | Midline |
| ss | Subspinale | The deepest point seen in the profile view below the anterior nasal spine (orthodontic point A) | Midline |
| mp | Midphiltrum | Median point midway between ss and pr | Midline |
| pr | Prosthion | Median point between the central incisors on the anterior most margin of the maxillary alveolar rim | Midline |
| id | Infradentale | Median point at the superior tip of the septum between the mandibular central incisors | Midline |
| sm | Supramentale | Deepest median point in the groove superior to the mental eminence (orthodontic point B) | Midline |
| pg | Pogonion | Most anterior median point on the mental eminence of the mandible | Midline |
| me | Menton | Most inferior median point of the mental symphysis (may not be the inferior point on the mandible as the chin is often clefted on the inferior margin) | Midline |
| gn | Gnathion | Median point halfway between pg and me | Midline |
| msoL | Mid-supraorbital | Point on the anterior aspect of the superior orbital rim, at a line that vertically bisects the left orbit (left) | Left |
| msoR | Mid-supraorbital | Point on the anterior aspect of the superior orbital rim, at a line that vertically bisects the right orbit (right) | Right |
| mioL | Mid-infraorbital | Point on the anterior aspect of the inferior orbital rim, at a line that vertically bisects the orbit (Left) | Left |
| mioR | Mid-infraorbital | Point on the anterior aspect of the inferior orbital rim, at a line that vertically bisects the orbit (Right) | Right |
| acL | Alar curvature point | Hard tissue approximation of soft tissue ac, approximately 5 mm lateral to al (Left) | Left |
| acR | Alar curvature point | Hard tissue approximation of soft tissue ac, approximately 5 mm lateral to al (Right) | Right |
| goL | Gonion | Point on the rounded margin of the angle of the mandible, bisecting two lines one following vertical margin of ramus and one following horizontal margin of corpus of mandible (Left) | Left |
| goR | Gonion | Point on the rounded margin of the angle of the mandible, bisecting two lines one following vertical margin of ramus and one following horizontal margin of corpus of mandible (Right) | Right |
| zyL | Zygion | Instrumentally determined as the most lateral point on the left zygomatic arch zygomatic arch (Left) | Left |
| zyR | Zygion | Instrumentally determined as the most lateral point on the right zygomatic arch | Right |
| sCL | SupraCanine | Point on superior alveolar ridge superior to the crown of the Left maxillary canine | Left |
| sCR | SupraCanine | Point on superior alveolar ridge superior to the crown of the right maxillary canine | Right |
| iCL | InfraCanine | Point on inferior alveolar ridge inferior to the crown of the left mandibular canine | Left |
| iCR | InfraCanine | Point on inferior alveolar ridge inferior to the crown of the right mandibular canine | Right |
| ecm2(s)L | Ectomolare | Most lateral point on the buccal alveolar margin on the maxilla, at the center of the left second molar position. | Left |
| ecm2(s)R | Ectomolare | Most lateral point on the buccal alveolar margin on the maxilla, at the center of the right second molar position. | Right |
| ecm2(i)L | Ectomolare | Most lateral point on the buccal alveolar margin on the mandible, at the center of the left second molar position. | Left |
| ecm2(i)R | Ectomolare | Most lateral point on the buccal alveolar margin on the mandible, at the center of the right second molar position. | Right |
| mrL | Mid-ramus | Midpoint along the shortest antero-posterior depth of the left  ramus, in the masseteric fossa, and usually close to the level of the level of the occlusal plane | Left |
| mrR | Mid-ramus | Midpoint along the shortest antero-posterior depth of the right ramus, in the masseteric fossa, and usually close to the level of the level of the occlusal plane | Right |
| mmbL | MidMandibular Border | Point on the inferior border of the corpus of the left mandible midway between pg and go | Left |
| mmbR | MidMandibular Border | Point on the inferior border of the corpus of the right mandible midway between pg and go | Right |
| alL | Alare | The most lateral point on the nasal ala on the left | Left |
| alR | Alare | The most lateral point on the nasal ala on the right | Right |

This file contains all of the aforementioned landmarks with their definitions. You can download it manually, but the code below allows for not doing that and loading them directly in the Slicer environment.

[FSTT Hard tissue.mrk.json](https://github.com/user-attachments/files/25114784/FSTT.Hard.tissue.mrk.json)

## FSTT Values used in the GUI
| Landmark Pair | Hard tissue landmark | Soft tissue landmark | Total weighted mean (mm) | SD (mm) |
|---------------|---------------------|---------------------|-------------------------|---------|
| op–op' | op | op' | 6 | 2 |
| v–v' | v | v' | 5 | 1.5 |
| g–g' | g | g' | 5.5 | 1 |
| n–se' | n | se' | 6 | 1.5 |
| mn–mn' | mn | mn' | 4.5 | 1.5 |
| rhi–rhi' | rhi | rhi' | 3 | 1 |
| ss–sn' | ss | sn' | 13.5 | 3.5 |
| mp–mp' | mp | mp' | 11.5 | 2.5 |
| pr–ls' | pr | ls' | 12 | 3 |
| id–li' | id | li' | 13.5 | 3 |
| sm–sm' | sm | sm' | 11 | 2 |
| pg–pg' | pg | pg' | 11 | 2.5 |
| gn–gn' | gn | gn' | 7.5 | 2.5 |
| me–me' | me | me' | 7 | 2.5 |
| mso–mso' | msoL | mso'L | 7 | 2 |
|  | msoR | mso'R | 7 | 2 |
| mio–mio' | mioL | mio'L | 6.5 | 3 |
|  | mioR | mio'R | 6.5 | 3 |
| ac–ac' | acL | ac'L | 10 | 3 |
|  | acR | ac'R | 10 | 3 |
| go–go' | goL | go'L | 12.5 | 6 |
|  | goR | go'R | 12.5 | 6 |
| zy–zy' | zyL | zy'L | 7.5 | 3 |
|  | zyR | zy'R | 7.5 | 3 |
| sC–sC' | sCL | sC'L | 10.5 | 2.5 |
|  | sCR | sC'R | 10.5 | 2.5 |
| iC–iC' | iCL | iC'L | 11 | 2.5 |
|  | iCR | iC'R | 11 | 2.5 |
| ecm2–sM2' | ecm2(s)L | sM2'L | 26 | 7 |
|  | ecm2(s)R | sM2'R | 26 | 7 |
| ecm2–iM2' | ecm2(i)L | iM2'L | 22 | 6.5 |
|  | ecm2(i)R | iM2'R | 22 | 6.5 |
| mr–mr' | mrL | mr'L | 19.5 | 5 |
|  | mrR | mr'R | 19.5 | 5 |
| mmb–mmb' | mmbL | mmb'L | 11 | 4 |
|  | mmbR | mmb'R | 11 | 4 |


## What does the code do?

- FHP realignment of CT scan (optional)
  
As most landmarks are described with the cranium in the Frankfurt Horizontal Plane, this function re-positions the scan bassed on the left and right porions and the left zygion (probably a misnomer; the inferiormost point on the left orbital rim)

- ROI cropping (optional)
  
If the scan includes more structures or unwanted items, this opens Slicer's own module to deal with them

- Bone segmentation (optional)
  
In case you wish to create a model segmentation based on Hounsfield Units, this function created one between the thresholding of 300 and the scan's maximum value

- Landmark placement helpers (midpoint, lateral, gonion, orbital)
  
For landmarks that are defined as depending on other landmarks or lines, this tool creates guidance to place them mathematically - these would STILL need to be manually adjusted onto bone surfaces.

- Peg generation (model and volume modes)
  
The code generates cylinders of the mean reported value of the FSTT at each landmark site, projecting from the bone surface "outwards" based on the landmarks surface environment. Although perpendicularity in in the code, the orientation of these pegs are based on their location (if on the left, points left and is perpendicualr to surface)


- Peg adjustment with sliders
  
The option to toggle these values between the maximum and minimum standard deviations reported in the literature


- Export to multiple formats
  
For practitioners who would like to continue the work in a more familiar environment 







# Bibliography

[^1]: 3D Slicer webpage https://www.slicer.org/
[^2]: Caple, J. and C. N. Stephan (2016). "A standardized nomenclature for craniofacial and facial anthropometry." International Journal of Legal Medicine 130(3): 863-879.
[^3]: Hona, T. W. P. T. and C. N. Stephan (2024). "Global facial soft tissue thicknesses for craniofacial identification (2023): a review of 140 years of data since Welcker’s first study." International Journal of Legal Medicine 138(2): 519–535.
[^4]:Stephan, C. N. and E. K. Simpson (2008). "Facial soft tissue depths in craniofacial identification (part I): An analytical review of the published adult data." J Forensic Sci 53(6): 1257–1272.


