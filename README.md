# RobotDeliver

Unity 6 (URP) simulator of a last-mile **delivery robot** with a self-driving **autopilot**. The simulation (sensors, world, robot) runs in Unity on Windows; the autopilot runs on the **ROS 2 (Jazzy)** side in Ubuntu and talks to Unity over **UDP**.

## How it works

1. Unity publishes sensors - lidar (`/scan`), odometry (`/odom`), `/tf`, cameras and GPS - to a UDP bridge.
2. The autopilot subscribes to the sensors, builds an **occupancy grid**, plans a path with **A***, and publishes `/cmd_vel` and `/plan`.
3. `/cmd_vel` is sent back to Unity and drives the robot wheels; `/map` and `/plan` are drawn on the HUD radar.
4. Click the world map to set a new **delivery goal**.

## Tech stack

- **Unity 6 / URP**, C# - simulation, sensors, traffic, HUD
- **ROS 2 Jazzy**, Python 3 - autopilot (perception -> planning -> control)
- **UDP** transport between Unity (Windows) and ROS 2 (Ubuntu, VM or WSL)
- A* path planning, occupancy-grid mapping

## Source layout

| Path | Contents |
|------|----------|
| `Assets/Scripts/Robot` | robot controller, built-in autopilot, control arbiter |
| `Assets/Scripts/Sensors` | lidar, GPS, encoder, cameras, parking sensor |
| `Assets/Scripts/ROS` | UDP transport, publisher registry, road-layer, map receiver |
| `Assets/Scripts/Traffic` | cars, intersections, traffic lights |
| `Assets/Scripts/UI` | telemetry, world map, radar, help, demo run |
| `tools/` | ROS 2 side: UDP-ROS bridge, autopilot, map/plan forwarder |

## Run

Full setup is in **`RobotDeliver-guide.pdf`**. In short:

1. Start the three ROS 2 processes in Ubuntu - the UDP-ROS bridge, the autopilot and the map/plan forwarder.
2. Set the VM IP in `Assets/Scripts/ROS/RosConnectionManager.cs`.
3. Run `RobotDeliver.exe` (or press Play in the Unity Editor).

## Hotkeys

`WASD` - manual drive | `P` - autopilot mode | `J` - cycle camera | `V` - robot view | `Enter` - demo run | click the map - set a delivery point.