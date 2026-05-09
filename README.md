# CARLA Autonomous Driving Simulation

A Python-based autonomous driving project built on the [CARLA simulator](https://carla.org/) (v0.9.14). The notebook demonstrates progressively complex driving scenarios — from spawning a single vehicle to a full self-driving agent with real-time ML steering, object detection, and traffic light awareness.

---

## Features

- **Vehicle & sensor spawning** — Spawn cars and attach RGB cameras with configurable resolution and mount offsets.
- **Route planning** — Use `GlobalRoutePlanner` to trace and visualise routes between two map locations.
- **Speed controller** — Simple throttle controller to maintain a target speed (default 20 km/h).
- **Autonomous agent** — Multi-mode driving system with:
  - Hough-transform-based lane steering
  - ML steering via a trained CNN (`DrivingNet`)
  - YOLO object detection with bounding-box overlays
  - Traffic light monitoring and threat classification (`CLEAR` / `RED_LIGHT` / `OBJ_DANGER`)
  - Stuck detection and recovery
- **Data collection & training** — Record `(image, steering_angle)` pairs while driving and retrain the model in the background.
- **NPC traffic** — Spawn up to 50 vehicles and 20 pedestrians controlled by CARLA's Traffic Manager and AI walker controllers.
- **Pygame dashboard** — Live HUD showing speed, steering, throttle, drive mode, ML confidence, and sensor feeds (front + rear cameras, heatmap, detection panel).
- **Model evaluation** — Confusion matrix and class-wise accuracy plots using scikit-learn and seaborn.

---

## Requirements

| Dependency | Purpose |
|---|---|
| CARLA 0.9.14 | Simulator & Python API |
| Python 3.8+ | Runtime |
| `numpy` | Array/image manipulation |
| `opencv-python` (`cv2`) | Camera feed display & image processing |
| `networkx` | Route graph (used internally by GlobalRoutePlanner) |
| `pygame` | Dashboard rendering & keyboard input |
| `torch` / `torchvision` | DrivingNet training & inference |
| `ultralytics` | YOLOv8 object detection |
| `scikit-learn` | Model evaluation metrics |
| `matplotlib` / `seaborn` | Evaluation plots |
