# FAQ

This page collects common questions and answers in a simple, scannable format. Each question is shown as a heading, and the answer is placed in a collapsible section so readers can expand only the topics they need.

## Getting started

### What if after the startup robot doesn't stand up straight?

:::{dropdown} Answer
The issue is caused by edge case behavior and is fixed. Please contact the MAB Robotics team to get the fix.

Until the fix is installed, follow this workaround. In the remote, click `IDLE`, then use {ref}`Command Switch <user-interface>` to get into the Power section, and:

- click `DISABLE BUS`
- set up the robot in the starting {ref}`position lying down <general-dimensions>`, like on the technical drawings
- click `ENABLE BUS`
- click `HEALTH CHECK`

Then go back to the Control Section and follow the normal starting routine.

If the error is still there, redo the procedure, but instead of laying the robot flat, rotate the problematic joint by several dozen degrees in any direction. It may take a few tries. Once a position works, use it as the starting position.
:::

### How do I know when a control command has finished?

:::{dropdown} Answer
Commands on `/hb50/control_command` are sent on a topic, so there is no completion feedback. The result of each command (accepted or rejected) is reported on `/hb50/status`.

Before sending the next command, wait about 2 s after `stand_up` and `idle`, and about 0.5 s after the other commands. Sending commands too quickly one after another can make the robot unstable.
:::

### What does the E-stop do?

:::{dropdown} Answer
The E-stop disconnects the leg bus from the power source in hardware, without depending on the software. The actuators lose power completely and the robot falls. Use it only in an emergency, and use `IDLE` in normal operation. See {ref}`E-stop <e-stop>`.
:::

## Access

### What are the passwords to the robot computers, the Steam Deck and the router?

:::{dropdown} Answer
The passwords are shipped together with the robot. If you did not receive them, please contact the MAB Robotics team.

The usernames, addresses and hostnames are listed in [Networking](Software/Networking.md). You can change the passwords. This doesn't affect the robot software, since the communication between the computers and the Steam Deck is handled by ROS 2.
:::

## Software and integration

(faq-version)=

### How do I check which software version runs on my robot?

:::{dropdown} Answer
From any computer connected to the robot (v1.1.0 and newer), subscribe to the version topic:

```bash
ros2 topic echo --once /hb50/version_data/robot
```

The message is published with transient local durability, so a subscriber started at any time receives it. The Steam Deck version is published on `/hb50/version_data/deck`. See [VersionData](Software/Messages.md).

On the robot itself:

- v1.3.0 and newer: `dpkg-query -W hb50-robot`, see [Software Update](Software/Updating.md),
- v1.1.0 to v1.2.0: `cat /home/hb/install/hb50_commons/share/hb50_commons/VERSION`.

If neither the topic nor the file exists, the robot runs a version older than 1.1.0. To update, see {ref}`Moving from v1.2.0 or older <moving-from-v1-2>`.
:::

### How do I control the robot without the Steam Deck?

:::{dropdown} Answer
Publish the same commands that the `HB50 Remote` application sends:

- control commands (`enable`, `stand_up`, `walk`, `idle`, ...) on `/hb50/control_command`, see {ref}`Control command <control-command>`,
- velocity commands on `/hb50/velocity_command`, see {ref}`Velocity command <velocity-command>`,
- power commands (`enable_leg_bus`, `disable_leg_bus`, `healthcheck`, `shutdown`, ...) with the `/hb50/bridge_control` service, see [Software Overview](Software/Overview.md).

For example:

```bash
ros2 topic pub --once /hb50/control_command std_msgs/msg/String "{data: enable}"
```

:::

### Can I change the robot parameters?

:::{dropdown} Answer
All parameters are held by `config_node` and can be listed and changed with the standard ROS 2 tools:

```bash
ros2 param list /hb50/config_node
ros2 param set /hb50/config_node <name> <value>
```

Changes are lost on restart unless saved with the `/hb50/config_save` service. `/hb50/config_restore_default` restores the default configuration.

```{warning}
Be very careful when changing parameters, especially those used by the MPC and WBC. Wrong values can make the robot move rapidly and damage itself. Changes to the parameters are made at your own risk.
```

:::

### Can I run my own controller, for example an RL policy?

:::{dropdown} Answer
Yes. See [Custom Control](Software/CustomControl.md) for where to run it (APC or LPC), the workflow, the command priority and the safety rules. Your node publishes `JointCommand` messages to `/hb50/joint_command` and can take over from the standing robot, without going back to the lying position.

Running your own ROS 2 nodes and using the `hb50_commons` message definitions is allowed. Don't modify the installed MAB packages, so that later updates install cleanly. Running a custom controller on the robot is at your own risk, so test it in simulation first.
:::

### Which joint limits should my controller respect?

:::{dropdown} Answer
Use the limits from the models in the [robot_models](https://github.com/mabrobotics/robot_models) repository. They match the actuator limits.

The actuators do not enforce position limits. `control_node` checks them only for its own commands, and `bridge_node` doesn't check them at all, so a custom controller must clip its own position targets.
:::

### What are the control rates and the command latency?

:::{dropdown} Answer

- The joint PD control runs on the actuators at 40 kHz, see the [MD documentation](https://mabrobotics.github.io/MD80-x-CANdle-Documentation/MD/motion.html).
- `bridge_node` runs at about 500 Hz and sends the latest command to the actuators every cycle. A custom controller can publish at a lower rate, but should publish at a fixed rate.
- From publishing a `JointCommand` on the LPC to the actuators receiving it takes about 2–4 ms. From the APC, the internal network adds to this.

:::

### ROS 2 stalls for a short time when I start new nodes. Is this expected?

:::{dropdown} Answer
The robot uses the ROS 2 Jazzy default DDS (Fast DDS) without custom configuration. Short stalls while new nodes start are caused by DDS discovery. Start all your nodes before handing control to them.
:::

### Are the URDF and MuJoCo models identified on the real robot?

:::{dropdown} Answer
The models in [robot_models](https://github.com/mabrobotics/robot_models) are based on CAD and then adjusted to match the real robot as closely as possible.
:::

### What does `foot_force_est` in `RobotState` contain?

:::{dropdown} Answer
The estimated ground reaction force of each foot in N, in the body frame. It is calculated from the measured joint torques and the leg Jacobian ($F = -J^{-T} \tau$). Near singular leg configurations it is set to zero.

In software older than v1.3.0 the field held a foot acceleration term instead of a force. Update the robot to use it, see [Software Update](Software/Updating.md).
:::

## Support

### What should I send when reporting a problem?

:::{dropdown} Answer
To help us find the cause quickly, please include:

- the robot software version, see {ref}`How do I check which software version runs on my robot? <faq-version>`,
- the robot parameters: `ros2 param dump /hb50/config_node`,
- a description of what you did before the problem appeared, and a video if possible,
- the robot software log `~/.hb50.log` from the LPC, see [Software Platform](Software/Platform.md).
:::
