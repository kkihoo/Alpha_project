# Autonomous parking with a LIMO robot

A small robot finds an empty parking space with its camera, sets the space as its goal, and drives there. It runs on the WeGo LIMO platform with ROS 1.

This was a two-person team project in the Vertically Integrated Projects (VIP) course at Inha University in fall 2024.

![The robot drives to a goal pose while a laptop shows its map in RViz](docs/images/navigation.gif)

The recording is shown at four times the original speed.

## How it works

```mermaid
flowchart LR
    A["LiDAR"] --> B["Gmapping<br>2D map"]
    C["RGB-D camera"] --> D["YOLOv11s-seg<br>parking space mask"]
    D --> E["Center of the<br>largest space"]
    E --> F["Camera calibration<br>image to robot frame"]
    F --> G["Navigation<br>A* and DWA"]
    B --> G
    G --> H["LIMO"]
```

1. Gmapping builds a 2D occupancy grid from the LiDAR while the robot moves.
2. A segmentation model marks the parking spaces in the camera image.
3. The center of the largest empty space becomes the waypoint, and camera calibration converts it to robot coordinates.
4. A* plans the route on the saved map, and DWA follows it around obstacles. In a place without a saved map, the robot uses DWA alone.

| Camera image and detected spaces | Waypoint in the image and in RViz |
| --- | --- |
| ![Two floor markings detected as parking spaces](docs/images/segmentation.jpg) | ![Yellow waypoint inside a parking space, with its position in RViz](docs/images/waypoint.jpg) |

## Segmentation model

The model was trained on hand-labeled images of real parking lots. It has eight classes, including parking areas, parking lines, vehicles, and pillars.

| Setting | Value |
| --- | --- |
| Model | YOLOv11s-seg |
| Images | 3,360 for training, 430 for validation |
| Training | 200 epochs, batch size 16, AdamW, learning rate 0.001 |
| mAP50 | 0.65 |
| mAP50-95 | 0.52 |

## What did not work

- The project started as reinforcement learning for parking, and the slides and poster still have that title. We did not manage to apply reinforcement learning, so the robot relies on A* and DWA.
- Segmentation was weaker in complex scenes and in very bright or dark light.
- Surface texture and lighting left outliers in the maps we made with the real robot. The maps from the Gazebo simulator were clean.

## Files

The ROS code is not in this repository.

- [Slides](docs/slides.pdf)
- [Poster](docs/poster.pdf)
