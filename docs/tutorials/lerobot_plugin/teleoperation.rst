=============
Teleoperation
=============

By running the following code, you can start your first **SAFE** teleoperation:

.. note::

    Make sure to replace the IP addresses and camera serial numbers/index with your own.

.. tabs::

    .. group-tab:: Left Glide - Core

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=widowxcore_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30}
                    }" \
                --robot.staged_positions='[0, 0, 0, 0, 0, -0.785, 0]' \
                --teleop.type=glideleft_leader_teleop \
                --teleop.ip_address=192.168.1.2 \
                --teleop.id=leader \
                --display_data=true

    .. group-tab:: Left Glide - Pro

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=widowxpro_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30}
                    }" \
                --robot.staged_positions='[0, 0, 0, 0, 0, -0.785, 0]' \
                --teleop.type=glideleft_leader_teleop \
                --teleop.ip_address=192.168.1.2 \
                --teleop.id=leader \
                --display_data=true

    .. group-tab:: Cockpit - Core Workbench

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=bi_widowxcore_follower_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=bimanual_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --teleop.type=bi_glide_leader_teleop \
                --teleop.left_arm_ip_address=192.168.1.2 \
                --teleop.right_arm_ip_address=192.168.1.3 \
                --teleop.id=bimanual_leader \
                --display_data=false

    .. group-tab:: Cockpit - Pro Workbench

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=bi_widowxpro_follower_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=bimanual_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --teleop.type=bi_glide_leader_teleop \
                --teleop.left_arm_ip_address=192.168.1.2 \
                --teleop.right_arm_ip_address=192.168.1.3 \
                --teleop.id=bimanual_leader \
                --display_data=false

    .. group-tab:: Cockpit - Rivet

        Make sure the Cockpit has a wired Ethernet connection with the Rivet.

        .. TODO(@schromya): Link to the Rivet wired teleoperation setup

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=rivet_widowxpro_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=bimanual_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --teleop.type=bi_rivet_glide_leader_teleop \
                --teleop.left_arm_ip_address=192.168.1.2 \
                --teleop.right_arm_ip_address=192.168.1.3 \
                --teleop.id=bimanual_leader \
                --display_data=false

    .. group-tab:: Trossen AI Solo

        .. code-block:: bash

            uv run lerobot-teleoperate \
                --robot.type=widowxai_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    }" \
                --teleop.type=widowxai_leader_teleop \
                --teleop.ip_address=192.168.1.2 \
                --teleop.id=leader \
                --display_data=true

    .. group-tab:: Trossen AI Stationary

        .. code-block:: bash

            uv run lerobot-teleoperate \
            --robot.type=bi_widowxai_follower_robot \
            --robot.left_arm_ip_address=192.168.1.5 \
            --robot.right_arm_ip_address=192.168.1.4 \
            --robot.id=bimanual_follower \
            --robot.cameras="{
                cam_high: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_low: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_left_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_right_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                }" \
            --teleop.type=bi_widowxai_leader_teleop \
            --teleop.left_arm_ip_address=192.168.1.3 \
            --teleop.right_arm_ip_address=192.168.1.2 \
            --teleop.id=bimanual_leader \
            --display_data=false

    .. group-tab:: Trossen AI Mobile

        .. code-block:: bash

            uv run lerobot-teleoperate \
            --robot.type=mobileai_robot \
            --robot.left_arm_ip_address=192.168.1.5 \
            --robot.right_arm_ip_address=192.168.1.4 \
            --robot.id=mobile_follower \
            --robot.cameras="{
                cam_high: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_left_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_right_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                }" \
            --teleop.type=mobileai_leader_teleop \
            --teleop.left_arm_ip_address=192.168.1.3 \
            --teleop.right_arm_ip_address=192.168.1.2 \
            --teleop.id=mobile_leader \
            --display_data=false

.. tip::

    To stop the teleoperation, press :kbd:`CTRL+C` in the terminal.

Teleoperation Configuration
===========================

.. note::

    For additional configuration options, use the command below to see all available command line arguments:

    .. code-block:: bash

        uv run lerobot-teleoperate --help

When using the robot in teleoperation mode you can specify command line arguments to customize the behavior:

- ``--fps`` (int): The number of frames per second to send to the robot.
- ``--teleop_time_s`` (int): The duration of the teleoperation in seconds.
- ``--robot.max_relative_target`` (float): limits the magnitude of the relative positional target vector for safety purposes (default: 5.0). Once you’re confident in controlling the robot safely, you can remove this restriction by setting it to null.
- ``--robot.loop_rate`` (int): Control loop rate in Hz (default: 30)
- ``--robot.end_effector`` / ``--robot.left_arm_end_effector`` / ``--robot.right_arm_end_effector`` (str): By default, this is set to ``core_follower_delta_zed_x_nano``. Swap to ``core_follower_compliant_zed_x_nano`` if you are using a compliant end-effector on the Core or Pro arms.
