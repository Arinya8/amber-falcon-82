# PS2: Aerial Traffic Counter (enhanced prompt)

> 24-hour hackathon build prompt, bulletified. Source: Minakshi's PS prompt set. Paste into an AI assistant for planning only; the team must lead design, build and validation (Udbhav AI rule).

- Act as a senior computer vision engineer, object detection specialist, product architect, and pragmatic hackathon technical lead.
- Analyze the problem statement: "Aerial Traffic Counter".
- The objective is to build a web application that accepts an aerial image, detects cars using a pretrained object detection model, displays bounding boxes and confidence scores, and calculates the total number of detected vehicles.
- The analyst must be able to remove false detections or add missed vehicles and immediately see the corrected count.
- The solution must evaluate one refinement using both sparse and crowded traffic scenes.

- Your task is to convert this problem statement into a technically feasible, measurable MVP that a student team can build and demonstrate within 24 hours.

## 1. Problem Definition

- Identify the primary user, operational scenario, current traffic-counting workflow, and limitations of manual counting or uncorrected automated detection.
- Define the specific problem caused by missed vehicles, false detections, overlapping objects, image resolution, and differences in traffic density.
- Separate symptoms from underlying technical causes.
- Distinguish source-supported requirements from assumptions.
- Formulate a concise, testable problem statement and identify the evidence needed to validate it.

## 2. MVP And Workflow

- Define the minimum prototype around this workflow: aerial image upload → image validation → pretrained vehicle detection → bounding-box generation → confidence display → initial vehicle count → manual addition/removal of detections → corrected count.
- Specify user interactions, input formats, outputs, and expected behavior.
- Identify what can be simulated manually.
- Define the minimum image dataset required, including sparse and crowded scenes, and establish scope exclusions.

## 3. Technical Architecture And Features

- Recommend an appropriate pretrained object detection model and explain the selection based on inference speed, implementation complexity, accuracy, and hardware requirements.
- Define image preprocessing, detection confidence thresholds, bounding-box representation, backend endpoints, and frontend overlay rendering.
- Explain how the frontend can support adding and removing bounding boxes without rerunning inference.
- Propose one meaningful refinement, such as image tiling or confidence-threshold adjustment.
- Explain its implementation and expected tradeoffs.
- Avoid attempting multiple optimization techniques simultaneously.

## 4. Metrics And Validation

- Define baseline and refined mean absolute count error using manually verified ground-truth counts.
- Specify how sparse and crowded scenes will be evaluated using the same test conditions.
- Define detection precision, recall, counting error, inference time, and manual correction frequency.
- Set measurable success and failure thresholds before testing.
- Require documentation of at least one missed-car example.
- Explain how to report improvements honestly, including cases where refinement makes performance worse.

## 5. Three-Phase Execution Roadmap

- Create exactly three sequential phases:

### Phase 1: Dataset selection, ground-truth annotation, pretrained detector setup, and baseline inference.

### Phase 2: Backend API, bounding-box visualization, editable detections, and corrected count calculation.

### Phase 3: One refinement experiment, sparse-versus-crowded evaluation, error analysis, and final demonstration.

- For each phase, specify tasks, deliverables, owner roles, effort estimates, dependencies, acceptance criteria, and fallback options.
- Fit all work within 24 hours.

## 6. Final Demonstration

- Define a reproducible demonstration using at least one sparse scene, one crowded scene, and one scene containing a missed vehicle.
- Show the original detection count, manually corrected count, and baseline-versus-refined MAE.
- Define exactly what evidence should be presented to judges.
- Explicitly exclude live drone feeds, continuous video tracking, traffic prediction, vehicle identification, and large-scale surveillance unless independently necessary.

- OUTPUT: Deliver an implementation-ready MVP blueprint with concrete technical choices, feature priorities, evaluation metrics, and a realistic three-phase 24-hour execution plan.
- Optimize for demonstrable detection and correction workflows, not an unnecessarily ambitious traffic analytics platform.

