[README (3).md](https://github.com/user-attachments/files/36902602/README.3.md)
# Robotic Docking Station Models and Simulation

A collection of CAD-exported robot descriptions and simulator assets for a docking-station concept. The repository preserves two development iterations: a ROS 2/Gazebo-oriented package (`dock`) and an earlier ROS 1 Catkin package (`docking_station`).

## Project overview

The docking-station model is composed of a base and two door links connected by joints. The packages include URDF/SDF descriptions and STL geometry for visual and collision representation. A depot world and Gazebo bridge configuration are included in the ROS 2-oriented package; the ROS 1 package includes display and Gazebo launch files.

## Included components

### ROS 2 / Gazebo-oriented package — `ros2_ws/src/dock`

- SDF model and model metadata.
- URDF docking-station description.
- Base, left-door and right-door STL meshes, with visual and collision directories.
- Depot SDF world.
- Gazebo bridge YAML and ROS 2 launch scripts.

### ROS 1 / Catkin package — `ros1_ws/src/docking_station`

- SolidWorks-exported URDF description and STL meshes.
- Joint-name configuration.
- RViz display and Gazebo launch files.
- Catkin package metadata and CMake configuration.

## Architecture at a glance

```mermaid
flowchart TB
    A[Docking-station CAD geometry] --> B[URDF / SDF descriptions]
    B --> C[Visual and collision meshes]
    B --> D[ROS 2 / Gazebo-oriented package]
    B --> E[ROS 1 / Catkin package]
    D --> F[Gazebo world and bridge configuration]
    E --> G[RViz and Gazebo launch files]
```

## Repository layout

```text
.
├── ros2_ws/
│   └── src/dock/              # ROS 2 / Gazebo-oriented iteration
├── ros1_ws/
│   └── src/docking_station/   # ROS 1 / Catkin iteration
└── README.md
```

## Build environment

The two packages target different ROS generations and should be treated as separate workspaces.

ROS 2 build attempt:

```bash
source /opt/ros/<ros2-distro>/setup.bash
cd ros2_ws
rosdep install --from-paths src --ignore-src -r -y
colcon build --symlink-install
```

ROS 1 build attempt:

```bash
source /opt/ros/<ros1-distro>/setup.bash
cd ros1_ws
rosdep install --from-paths src --ignore-src -r -y
catkin_make
```

Replace the distro placeholders with the distributions installed in your environment. These commands are starting points; this snapshot has not been verified from a clean environment.

## Current development status

This repository is a portfolio snapshot of the docking-station modelling work, not a verified release. The ROS 1 and ROS 2 folders represent separate iterations, not a single cross-version runtime. The ROS 2 package contains incomplete package metadata/install references, and the supplied files do not include a dedicated door-actuation controller. The model geometry and joint descriptions are present, but joint actuation and end-to-end simulation behavior should not be assumed to be complete.

## License and asset provenance

No repository-wide license is provided in this snapshot. Confirm ownership and redistribution rights for the CAD-derived meshes and any third-party assets before assigning a public license.
