# Camera & Lidar

The Honey Badger robot can be equipped with a camera, a Livox MID-360 lidar and LEDs. All of them are handled by the ROS 2 `payload_node` (package `hb50_payload`), which runs on the APC (Jetson Orin) in a ROS 2 Jazzy Docker container.

The software is installed on the APC from the `hb50-payload` package and configured in `/etc/hb50/payload.yaml`, see {ref}`Configuration <payload-configuration>` and {ref}`Installation <payload-installation>`.

## Remote controller interface

```{figure} ./img/deck_camera.png
:alt: deck_camera
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

When the robot detects the payload, that is when `payload_node` is running, the payload buttons appear in the left menu of the `HB50 Remote` application:

| Name | Function |
| --- | --- |
| `CAMERA MENU` | Opens the camera menu. |
| `LIDAR: ON` / `OFF` | Starts or stops the lidar driver. Shown only when `lidar.config` is set. |
| `LEDS: ON` / `OFF` | Turns the LEDs on or off. Shown only when `leds.device` is set. |
| `REC: OFF` / `REC: <mm:ss>` | Starts or stops the {ref}`rosbag recording <rosbag-recording>`. While recording, the button shows the recording time. |

While a command is executed, the button shows `STARTING...` or `STOPPING...`. The camera, the lidar and the LEDs are off by default and have to be turned on each time `payload_node` starts.

When the enabled camera sends no pictures for 3 s, for example after it was unplugged, it is reconnected automatically as soon as it is available again.

### Camera menu

| Name | Function |
| --- | --- |
| `CAMERA: ON` / `OFF` | Starts or stops the camera. |
| Mode buttons (`WALK`, `INSPECT`, ...) | Switch the camera mode. One button with the resolution and frame rate is shown for each mode in `camera.modes`; the active mode is highlighted. |
| `SETTINGS` | Shows or hides the camera settings. |
| Camera picture | Tap to show the picture over the whole application, tap again to return. The frame rate is shown in the top right corner, `CAMERA OFF` or `NO SIGNAL` when no pictures arrive. |
| `SNAPSHOT` | Saves the current camera picture on the Steam Deck in `~/Pictures/hb50/`. |

The camera settings contain:

| Name | Function |
| --- | --- |
| `-` / `+` | Change the JPEG quality (`QUALITY`) of the active camera mode in steps of 10, from 10 to 90 or `ORIGINAL` (camera frames sent unchanged). Lower quality is smoother over a weak Wi-Fi connection. |
| `FLIP 180°: ON` / `OFF` | Turns the `camera.rotate_180` rotation on and off, for a camera mounted upside down. |

```{figure} ./img/deck_camera_advanced.png
:alt: deck_camera_advanced
:class: bg-primary mb-1
:align: center
:class: no-scaled-link
```

Settings changed in the remote apply until `payload_node` restarts. To keep them, set them in `/etc/hb50/payload.yaml`.

The result of each command is shown in the status console.

(rosbag-recording)=

## Rosbag recording

`payload_node` can record a rosbag, started and stopped with the `/hb50/payload/rosbag/record` service (`std_srvs/srv/SetBool`) or the `REC` button of the `HB50 Remote` application. The rosbag is saved in MCAP format on the APC in `~/rosbags/payload_<date>_<time>` of the user the payload runs as, and contains the topics:

- `/hb50/bridge_state_10hz`,
- `/hb50/robot_state_10hz`,
- `/hb50/payload/camera/locomotion/compressed`,
- `/hb50/payload/lidar/points`, when `lidar.config` is set.

The camera and the lidar are not enabled by the recording, enable them first to record their data.

```{warning}
Always stop the recording before turning off the robot or the APC, otherwise the rosbag can be damaged. Stopping or restarting the `hb50-payload` service closes an open rosbag properly.
```

## Camera and lidar topics

`payload_node` and the lidar driver publish to the following topics:

| Topic | Message Type | QoS | Publish Rate |
| --- | --- | --- | --- |
| `/hb50/payload/camera/locomotion/compressed` | `sensor_msgs/msg/CompressedImage` | Reliable, depth 1 | camera mode frame rate |
| `/hb50/payload/lidar/points` | `sensor_msgs/msg/PointCloud2` | Reliable | 10 Hz |
| `/hb50/payload/lidar/imu` | `sensor_msgs/msg/Imu` | Reliable | 200 Hz |
| `/hb50/payload/lidar/points_preview` | `sensor_msgs/msg/PointCloud2` | Reliable, depth 1 | 10 Hz |
| `/tf_static` | `tf2_msgs/msg/TFMessage` | Reliable | as needed |

The camera images are JPEG compressed. The camera topic name contains `camera.name`, `locomotion` by default.

`/hb50/payload/lidar/points` contains the full Livox point cloud. `/hb50/payload/lidar/points_preview` contains only the x, y, z coordinates of every `lidar.preview_decimation`-th point, and is meant for viewing the point cloud over Wi-Fi, for example in RViz. It is published only while there is a subscriber.

```{note}
For precise definition of QoS check: {ref}`qos-information`.
```

## Payload services

| Service | Interface Type | Function |
| --- | --- | --- |
| `/hb50/payload/camera/enable` | `std_srvs/srv/SetBool` | `true` starts the camera, `false` stops it. |
| `/hb50/payload/lidar/enable` | `std_srvs/srv/SetBool` | `true` starts the lidar driver, `false` stops it. |
| `/hb50/payload/leds/enable` | `std_srvs/srv/SetBool` | `true` turns the LEDs on, `false` turns them off. Available only when `leds.device` is set. |
| `/hb50/payload/rosbag/record` | `std_srvs/srv/SetBool` | `true` starts a rosbag recording, `false` stops it, see {ref}`rosbag-recording`. |

Example of use:

```bash
ros2 service call /hb50/payload/camera/enable std_srvs/srv/SetBool "{data: true}"
```

The response to enabling the lidar is sent when the first lidar data arrives, which can take a few seconds.

(payload-configuration)=

## Configuration

The payload is configured in the following files:

| File | Contents |
| --- | --- |
| `/etc/hb50/payload.yaml` | Camera, lidar and LED settings. |
| `/etc/hb50/mid360.json` | Lidar and APC network addresses. |
| `/etc/default/hb50-payload` | Robot name (`ROBOT_NS`), `ROS_DOMAIN_ID`, and the user the payload runs as (`HB50_USER`, the first user of the APC when empty). |

`ROBOT_NS` and `ROS_DOMAIN_ID` must match the robot settings, see [Platform](../Software/Platform.md). Changes are applied with:

```bash
sudo systemctl restart hb50-payload
```

Package updates keep changed configuration files. When a new version also changes a default, it is saved next to the changed file as `<file>.dpkg-dist`.

The default `/etc/hb50/payload.yaml`:

```yaml
/**:
  ros__parameters:
    camera:
      device: /dev/video0
      name: locomotion
      mode: walk
      modes:
        walk: [640, 480, 30, 50]
        inspect: [1920, 1080, 5]
      rotate_180: false
      mount: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
      optical_offset: 0.0021
    lidar:
      config: mid360.json
      mount: [0.0, 0.0, 0.0, 0.0, 0.0, 0.0]
      preview_decimation: 10
    leds:
      device: "1a86:7523"
```

| Parameter | Function |
| --- | --- |
| `camera.device` | Video4Linux device of the camera. The camera must support MJPEG. |
| `camera.name` | Camera name, used in the image topic and the camera frame name. The `HB50 Remote` application displays the `locomotion` camera. |
| `camera.mode` | Active camera mode, one of `camera.modes`. Can be changed at runtime. |
| `camera.modes.<name>` | Camera mode: width, height, frame rate and optional JPEG quality (`[width, height, fps, quality]`). Quality 1–100 re-encodes the camera frames, which reduces the bandwidth; `0` or no value sends the camera frames unchanged. Modes can be added and renamed freely. |
| `camera.rotate_180` | Rotates the camera picture by 180°, for a camera mounted upside down. |
| `camera.mount` | Camera sensor position relative to the `<robot>/body` frame: `[x, y, z, roll, pitch, yaw]` in m and rad, with x along the lens axis. |
| `camera.optical_offset` | Distance of the optical center from the camera sensor along the lens axis in m, about the lens focal length. |
| `lidar.config` | Livox driver configuration file. Relative paths point to the folder of `payload.yaml`. Leave empty when no lidar is mounted. |
| `lidar.mount` | Lidar position relative to the `<robot>/body` frame: `[x, y, z, roll, pitch, yaw]` in m and rad. |
| `lidar.preview_decimation` | Every Nth lidar point is kept in the preview point cloud. |
| `leds.device` | USB `vendor:product` ID of the LCUS-1 USB relay that switches the LEDs. Leave empty when no LEDs are mounted. |

Only `camera.mode`, `camera.modes.<name>` and `camera.rotate_180` can be changed at runtime, for example:

```bash
ros2 param set /hb50/payload_node camera.mode inspect
```

Changing the other parameters requires a restart of the `hb50-payload` service.

The camera and lidar positions are published as static transforms from `<robot>/body` to `<robot>/camera_<name>` and `<robot>/lidar`, see [Geometry & Frames](../Software/Geometry.md). The camera images refer to the `<robot>/camera_<name>_optical` frame, placed `camera.optical_offset` in front of `<robot>/camera_<name>`, with z along the lens axis, x to the right and y down in the picture.

If the requested resolution is not supported by the camera, the closest supported one is used and a warning is logged. The camera always captures at 30 fps or more, and lower frame rates are achieved by dropping frames. When `camera.rotate_180` is on and no quality is set, the frames are re-encoded with quality 85.

The network settings of the lidar are stored in `/etc/hb50/mid360.json`. By default, the lidar uses the address 10.11.0.169 and sends data to the APC (10.11.0.11). If the lidar does not send data within 10 s of being enabled, the driver is stopped and an error suggesting a check of the connection and the addresses in `mid360.json` is returned.

(payload-installation)=

## Installation

The payload software is installed on the APC from the `hb50-payload_<version>_arm64.deb` package supplied by MAB. The first start downloads the ROS 2 Docker image, so the APC needs internet access during installation. Copy the package to the APC and install it (see [Network](../Software/Networking.md) for the APC address):

```bash
scp hb50-payload_<version>_arm64.deb hb-orin@10.11.0.11:
ssh hb-orin@10.11.0.11
sudo apt install ./hb50-payload_<version>_arm64.deb
```

The payload software runs as the `hb50-payload` systemd service. It starts right after the installation and after every boot, and restarts automatically 2 s after a crash. Its state and logs are available with:

```bash
systemctl status hb50-payload
journalctl -u hb50-payload -f
```

The service is stopped and started with:

```bash
sudo systemctl stop hb50-payload     # until the next boot
sudo systemctl start hb50-payload
sudo systemctl disable hb50-payload  # do not start at boot
sudo systemctl enable hb50-payload
```

Newer versions are installed with the same `apt install` command, which also restarts the service. The package is removed with `sudo apt remove hb50-payload`, or with `sudo apt purge hb50-payload` to delete the configuration files too.
