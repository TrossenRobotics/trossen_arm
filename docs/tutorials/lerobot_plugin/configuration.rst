=====================
Trossen Configuration
=====================

In order to use the Trossen AI Kits with LeRobot, you need to identify specifications for your setup.
The specifications include the IP address, model_name, and camera serial numbers.
we will pass the specifications in as arguments using ``--robot.ip_address``, ``--robot.type``, and ``--robot.cameras``.


The following steps will guide you on how to configure the Trossen AI Kits with LeRobot.

The configuration File for the follower arm for the Trossen AI Kits with LeRobot can be found in :guilabel:`lerobot_trossen/packages/lerobot_robot_trossen/src/lerobot_robot_trossen`.

The configuration File for the leader arm for the Trossen AI Kits with LeRobot can be found in :guilabel:`lerobot_trossen/packages/lerobot_teleoperation_trossen/src/lerobot_teleoperation_trossen`.

.. tabs::

    .. group-tab:: WidowX Follower

        .. code-block:: python

            class WidowXCoreEndEffector(str, Enum):
                core_follower_delta_zed_x_nano = "core_follower_delta_zed_x_nano"
                core_follower_compliant_zed_x_nano = "core_follower_compliant_zed_x_nano"


            class WidowXProEndEffector(str, Enum):
                pro_follower_delta_zed_x_nano = "pro_follower_delta_zed_x_nano"
                pro_follower_compliant_zed_x_nano = "pro_follower_compliant_zed_x_nano"


            class WidowXHeavyEndEffector(str, Enum):
                heavy_base = "heavy_base"


            # Shared configuration for all WidowX followers.
            @dataclass
            class WidowXFollowerConfig(RobotConfig):
                # IP address of the arm
                ip_address: str

                # `max_relative_target` limits the magnitude of the relative positional target vector for
                # safety purposes. Set this to a positive scalar to have the same value for all motors or None
                # to have no limit.
                max_relative_target: float | None = None

                # End effector type. Each subclass narrows the valid options.
                end_effector: Enum | None = None

                # Multiplier for computing minimum time (in seconds) for the arm to reach a target position.
                # The final goal time is computed as: min_time_to_move = multiplier / fps.
                # A smaller multiplier results in faster (but potentially jerky) motion.
                # A larger multiplier results in smoother motion but with increased lag.
                # A recommended starting value is 3.0.
                min_time_to_move_multiplier: float = 3.0

                # Control loop rate in Hz
                loop_rate: int = 30

                # Include per-joint velocity (`.vel`) in observations.
                include_velocity: bool = False

                # Include per-joint effort (`.eff`) in observations. This is the total motor effort, combining
                # gravity, friction, and any external load. Measured in Nm for the arm joints and N for the
                # gripper carriage. Nonzero even when the arm is holding still against gravity.
                include_effort: bool = False

                # Include per-joint external effort (`.ext_eff`) in observations. This is the estimated
                # externally applied effort, after gravity and friction compensation. Measured in Nm for the
                # arm joints and N for the gripper carriage. Useful for contact and force sensing; an unloaded
                # arm reports values near zero.
                include_external_effort: bool = False

                # cameras
                cameras: dict[str, CameraConfig] = field(default_factory=dict)
                # Troubleshooting: If one of your RealSense cameras freeze during
                # data recording due to bandwidth limit, you might need to plug the camera
                # on another USB hub or PCIe card.

                # Joint names for the WidowX follower arm
                joint_names: list[str] = field(
                    default_factory=lambda: [
                        "joint_0",
                        "joint_1",
                        "joint_2",
                        "joint_3",
                        "joint_4",
                        "joint_5",
                        "left_carriage_joint",
                    ]
                )

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The robot will move to these positions when first started and before the arm is sent to the
                # sleep position.
                staged_positions: list[float] = field(default_factory=lambda: [0, 0, 0, 0, 0, 0, 0])

            @RobotConfig.register_subclass("widowxai_follower_robot")
            @dataclass
            class WidowXAIFollowerConfig(WidowXFollowerConfig):
                # All other configuration is in WidowXFollowerConfig

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The robot will move to these positions when first started and before the arm is sent to the
                # sleep position.
                staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )

            @RobotConfig.register_subclass("widowxcore_follower_robot")
            @dataclass
            class WidowXCoreFollowerConfig(WidowXFollowerConfig):
                end_effector: WidowXCoreEndEffector = (
                    WidowXCoreEndEffector.core_follower_delta_zed_x_nano
                )


            @RobotConfig.register_subclass("widowxpro_follower_robot")
            @dataclass
            class WidowXProFollowerConfig(WidowXFollowerConfig):
                end_effector: WidowXProEndEffector = (
                    WidowXProEndEffector.pro_follower_delta_zed_x_nano
                )


            @RobotConfig.register_subclass("widowxheavy_follower_robot")
            @dataclass
            class WidowXHeavyFollowerConfig(WidowXFollowerConfig):
                end_effector: WidowXHeavyEndEffector = WidowXHeavyEndEffector.heavy_base

    .. group-tab:: Bi WidowX Follower

        .. code-block:: python

            @dataclass
            class BiWidowXFollowerRobotConfig(RobotConfig):
                # IP address of the arms
                left_arm_ip_address: str
                right_arm_ip_address: str

                # `max_relative_target` limits the magnitude of the relative positional target vector for
                # safety purposes. Set this to a positive scalar to have the same value for all motors
                left_arm_max_relative_target: float | None = None
                right_arm_max_relative_target: float | None = None

                # End effector type for each arm. Each subclass narrows the valid options.
                left_arm_end_effector: Enum | None = None
                right_arm_end_effector: Enum | None = None

                # Multiplier for computing minimum time (in seconds) for the arm to reach a target position.
                # The final goal time is computed as: min_time_to_move = multiplier / fps.
                # A smaller multiplier results in faster (but potentially jerky) motion.
                # A larger multiplier results in smoother motion but with increased lag.
                # A recommended starting value is 3.0.
                # This value is shared between both arms.
                min_time_to_move_multiplier: float = 3.0

                # Expected control loop rate in Hz (shared between both arms).
                loop_rate: int = 30

                # Include per-joint velocity (`.vel`) in observations (shared between both arms).
                include_velocity: bool = False

                # Include per-joint effort (`.eff`) in observations. This is the total motor effort, combining
                # gravity, friction, and any external load. Measured in Nm for the arm joints and N for the
                # gripper carriage. Nonzero even when the arm is holding still against gravity. Shared between
                # both arms.
                include_effort: bool = False

                # Include per-joint external effort (`.ext_eff`) in observations. This is the estimated
                # externally applied effort, after gravity and friction compensation. Measured in Nm for the
                # arm joints and N for the gripper carriage. Useful for contact and force sensing; an unloaded
                # arm reports values near zero. Shared between both arms.
                include_external_effort: bool = False

                # cameras (shared between both arms)
                cameras: dict[str, CameraConfig] = field(default_factory=dict)
                # Troubleshooting: If one of your RealSense cameras freeze during
                # data recording due to bandwidth limit, you might need to plug the camera
                # on another USB hub or PCIe card.

                # Joint names for each arm.
                left_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "left_joint_0",
                        "left_joint_1",
                        "left_joint_2",
                        "left_joint_3",
                        "left_joint_4",
                        "left_joint_5",
                        "left_left_carriage_joint",
                    ]
                )
                right_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "right_joint_0",
                        "right_joint_1",
                        "right_joint_2",
                        "right_joint_3",
                        "right_joint_4",
                        "right_joint_5",
                        "right_left_carriage_joint",
                    ]
                )

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The arms will move to these positions when first started and before they are sent to the
                # sleep position.
                left_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, 0, 0, 0, 0, -np.pi / 4, 0]
                )
                right_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, 0, 0, 0, 0, np.pi / 4, 0]
                )

            @RobotConfig.register_subclass("bi_widowxai_follower_robot")
            @dataclass
            class BiWidowXAIFollowerRobotConfig(BiWidowXFollowerRobotConfig):
                # All other configuration is in BiWidowXFollowerRobotConfig

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The arms will move to these positions when first started and before they are sent to the
                # sleep position.
                left_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )
                right_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )

            @RobotConfig.register_subclass("bi_widowxcore_follower_robot")
            @dataclass
            class BiWidowXCoreFollowerRobotConfig(BiWidowXFollowerRobotConfig):
                # All other configuration is in BiWidowXFollowerRobotConfig
                left_arm_end_effector: WidowXCoreEndEffector = (
                    WidowXCoreEndEffector.core_follower_delta_zed_x_nano
                )
                right_arm_end_effector: WidowXCoreEndEffector = (
                    WidowXCoreEndEffector.core_follower_delta_zed_x_nano
                )


            @RobotConfig.register_subclass("bi_widowxpro_follower_robot")
            @dataclass
            class BiWidowXProFollowerRobotConfig(BiWidowXFollowerRobotConfig):
                # All other configuration is in BiWidowXFollowerRobotConfig
                left_arm_end_effector: WidowXProEndEffector = (
                    WidowXProEndEffector.pro_follower_delta_zed_x_nano
                )
                right_arm_end_effector: WidowXProEndEffector = (
                    WidowXProEndEffector.pro_follower_delta_zed_x_nano
                )


            @RobotConfig.register_subclass("bi_widowxheavy_follower_robot")
            @dataclass
            class BiWidowXHeavyFollowerRobotConfig(BiWidowXFollowerRobotConfig):
                # All other configuration is in BiWidowXFollowerRobotConfig
                left_arm_end_effector: WidowXHeavyEndEffector = WidowXHeavyEndEffector.heavy_base
                right_arm_end_effector: WidowXHeavyEndEffector = WidowXHeavyEndEffector.heavy_base

    .. group-tab:: Rivet Follower

        .. code-block:: python

            # Configuration for a Rivet base without arms.
            @RobotConfig.register_subclass("rivet_robot")
            @dataclass
            class RivetRobotConfig(RobotConfig):
                # cameras
                cameras: dict[str, CameraConfig] = field(default_factory=dict)

                # Lift position to move to on connect (m above the bottom soft bound).
                lift_staged_position: float = 0.5

                # Cruise velocity used when moving the lift to a commanded position (m/s).
                lift_velocity: float = 0.2


            # Shared configuration for all Rivet robots with WidowX arms.
            @dataclass
            class RivetWidowXRobotConfig(RivetRobotConfig, BiWidowXFollowerRobotConfig):
                # All other configuration is in RivetRobotConfig and BiWidowXFollowerRobotConfig
                pass


            # Bi*FollowerRobotConfig must be listed first to use its model-specific end effectors.
            @RobotConfig.register_subclass("rivet_widowxcore_robot")
            @dataclass
            class RivetWidowXCoreRobotConfig(
                BiWidowXCoreFollowerRobotConfig, RivetWidowXRobotConfig
            ):
                # All other configuration is in BiWidowXCoreFollowerRobotConfig and RivetWidowXRobotConfig
                pass


            @RobotConfig.register_subclass("rivet_widowxpro_robot")
            @dataclass
            class RivetWidowXProRobotConfig(BiWidowXProFollowerRobotConfig, RivetWidowXRobotConfig):
                # All other configuration is in BiWidowXProFollowerRobotConfig and RivetWidowXRobotConfig
                pass

    .. group-tab:: Mobile AI

        .. code-block:: python

            @RobotConfig.register_subclass("mobileai_robot")
            @dataclass
            class MobileAIRobotConfig(BiWidowXAIFollowerRobotConfig):
                # Mobile AI uses the same configuration as BiWidowXAIFollowerRobotConfig.
                # The base of the kit does not require any configuration parameters.
                enable_base_motor_torque: bool = False

    .. group-tab:: Glide Leader

        .. code-block:: python

            # Shared configuration for all Trossen leader arms (WidowX and Glide).
            @dataclass
            class TrossenLeaderTeleopConfig(TeleoperatorConfig):
                # IP address of the arm
                ip_address: str

                # Joint names for the leader arm
                joint_names: list[str] = field(
                    default_factory=lambda: [
                        "joint_0",
                        "joint_1",
                        "joint_2",
                        "joint_3",
                        "joint_4",
                        "joint_5",
                        "left_carriage_joint",
                    ]
                )


            @dataclass
            class GlideLeaderTeleopConfig(TrossenLeaderTeleopConfig):
                # IP address and joint names are in TrossenLeaderTeleopConfig

                # The effort (N) that the Glide trigger maintains against the finger.
                trigger_effort: float = 0.0

                # The trigger is remapped linearly from its physical position to the range within
                # [trigger_remapping_min, trigger_remapping_max].
                trigger_remapping_min: float = 0.0
                trigger_remapping_max: float = 0.044  # Defaults to range of WidowX follower


            @TeleoperatorConfig.register_subclass("glideleft_leader_teleop")
            @dataclass
            class GlideLeftLeaderTeleopConfig(GlideLeaderTeleopConfig):
                # All other configuration is in GlideLeaderTeleopConfig
                pass


            @TeleoperatorConfig.register_subclass("glideright_leader_teleop")
            @dataclass
            class GlideRightLeaderTeleopConfig(GlideLeaderTeleopConfig):
                # All other configuration is in GlideLeaderTeleopConfig
                pass

    .. group-tab:: Bi Glide Leader

        .. code-block:: python

            @dataclass
            class BiTrossenLeaderRobotConfig(TeleoperatorConfig):
                # IP address of the arms
                left_arm_ip_address: str
                right_arm_ip_address: str

                # Joint names for each arm.
                left_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "left_joint_0",
                        "left_joint_1",
                        "left_joint_2",
                        "left_joint_3",
                        "left_joint_4",
                        "left_joint_5",
                        "left_left_carriage_joint",
                    ]
                )
                right_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "right_joint_0",
                        "right_joint_1",
                        "right_joint_2",
                        "right_joint_3",
                        "right_joint_4",
                        "right_joint_5",
                        "right_left_carriage_joint",
                    ]
                )

            @TeleoperatorConfig.register_subclass("bi_glide_leader_teleop")
            @dataclass
            class BiGlideLeaderRobotConfig(BiTrossenLeaderRobotConfig):
                # IP addresses and joint names are in BiTrossenLeaderRobotConfig

                # The effort (N) that each Glide trigger maintains against the finger.
                left_arm_trigger_effort: float = 0.0
                right_arm_trigger_effort: float = 0.0

                # The trigger is remapped linearly from its physical position to the range within
                # [trigger_remapping_min, trigger_remapping_max].
                trigger_remapping_min: float = 0.0
                trigger_remapping_max: float = 0.044  # Defaults to range of WidowX follower

    .. group-tab:: WidowX Leader (AI, Core)

        .. code-block:: python

            # Shared configuration for all Trossen leader arms (WidowX and Glide).
            @dataclass
            class TrossenLeaderTeleopConfig(TeleoperatorConfig):
                # IP address of the arm
                ip_address: str

                # Joint names for the leader arm
                joint_names: list[str] = field(
                    default_factory=lambda: [
                        "joint_0",
                        "joint_1",
                        "joint_2",
                        "joint_3",
                        "joint_4",
                        "joint_5",
                        "left_carriage_joint",
                    ]
                )

            @dataclass
            class WidowXLeaderTeleopConfig(TrossenLeaderTeleopConfig):
                # IP address and joint names are in TrossenLeaderTeleopConfig

                # "Staged" positions in rad for the arm and m for the gripper.
                #
                # The robot will move to these positions when first started and before the arm is sent to the
                # sleep position.
                staged_positions: list[float] = field(default_factory=lambda: [0, 0, 0, 0, 0, 0, 0])

            @TeleoperatorConfig.register_subclass("widowxai_leader_teleop")
            @dataclass
            class WidowXAILeaderTeleopConfig(WidowXLeaderTeleopConfig):
                # All other configuration is in WidowXLeaderTeleopConfig

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The robot will move to these positions when first started and before the arm is sent to the
                # sleep position.
                staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )

            @TeleoperatorConfig.register_subclass("widowxcore_leader_teleop")
            @dataclass
            class WidowXCoreLeaderTeleopConfig(WidowXLeaderTeleopConfig):
                # All other configuration is in WidowXLeaderTeleopConfig
                pass

    .. group-tab:: Bi WidowX Leader (AI, Core)

        .. code-block:: python

            @dataclass
            class BiTrossenLeaderRobotConfig(TeleoperatorConfig):
                # IP address of the arms
                left_arm_ip_address: str
                right_arm_ip_address: str

                # Joint names for each arm.
                left_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "left_joint_0",
                        "left_joint_1",
                        "left_joint_2",
                        "left_joint_3",
                        "left_joint_4",
                        "left_joint_5",
                        "left_left_carriage_joint",
                    ]
                )
                right_arm_joint_names: list[str] = field(
                    default_factory=lambda: [
                        "right_joint_0",
                        "right_joint_1",
                        "right_joint_2",
                        "right_joint_3",
                        "right_joint_4",
                        "right_joint_5",
                        "right_left_carriage_joint",
                    ]
                )

            # Shared configuration for all bimanual WidowX leaders.
            @dataclass
            class BiWidowXLeaderRobotConfig(BiTrossenLeaderRobotConfig):
                # IP addresses and joint names are in BiTrossenLeaderRobotConfig

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The arms will move to these positions when first started and before they are sent to the
                # sleep position.
                left_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, 0, 0, 0, 0, 0, 0]
                )
                right_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, 0, 0, 0, 0, 0, 0]
                )

            @TeleoperatorConfig.register_subclass("bi_widowxai_leader_teleop")
            @dataclass
            class BiWidowXAILeaderRobotConfig(BiWidowXLeaderRobotConfig):
                # All other configuration is in BiWidowXLeaderRobotConfig

                # "Staged" positions in rad for the arm and m for the gripper
                #
                # The arms will move to these positions when first started and before they are sent to the
                # sleep position.
                left_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )
                right_arm_staged_positions: list[float] = field(
                    default_factory=lambda: [0, np.pi / 3, np.pi / 6, np.pi / 5, 0, 0, 0]
                )

            @TeleoperatorConfig.register_subclass("bi_widowxcore_leader_teleop")
            @dataclass
            class BiWidowXCoreLeaderRobotConfig(BiWidowXLeaderRobotConfig):
                # All other configuration is in BiWidowXLeaderRobotConfig
                pass

    .. group-tab:: Rivet Leader

        .. code-block:: python

            @TeleoperatorConfig.register_subclass("bi_rivet_glide_leader_teleop")
            @dataclass
            class RivetGlideLeaderTeleopConfig(BiGlideLeaderRobotConfig):
                # Maximum linear velocity that can be commanded (m/s).
                max_linear_velocity: float = 0.8

                # Maximum angular velocity that can be commanded (rad/s).
                max_angular_velocity: float = 2.2

                # Velocity the lift goal moves at while a lift button is held (m/s).
                max_lift_velocity: float = 0.2

                # Range of lift positions that can be commanded (m above the bottom soft bound).
                min_lift_position: float = 0.0
                max_lift_position: float = 0.86

                # Lift position the leader starts at, should match the robot's lift_staged_position (m).
                lift_staged_position: float = 0.5

                # Linear Velocities set to 0 if input is less than this value (m/s).
                linear_deadzone: float = 0.05

                # Angular Velocities set to 0 if input is less than this value (rad/s).
                angular_deadzone: float = 0.2

    .. group-tab:: Mobile AI Leader

        .. code-block:: python

            @TeleoperatorConfig.register_subclass("mobileai_leader_teleop")
            @dataclass
            class MobileAILeaderTeleopConfig(BiWidowXAILeaderRobotConfig):
                # Mobile AI uses the same configuration as BiWidowXAILeaderRobotConfig.
                pass

Setup IP Address
----------------

.. note::

    By default, the IP address for a Trossen AI arm is set to ``192.168.1.2``.
    Make sure to change the IP addresses of your Trossen AI arms to match the ones that will be passed in the arguments.

To set up the IP address for the Trossen AI Arms, you must first ensure that the arms are connected to the same network as your computer.
Refer to :ref:`Arm Network Setup <getting_started/software_setup:Arm Network Setup>` for correct connection instructions.
Once connected, you can find or configure the IP address using the Arm Screen if your model is a Core, Pro, or Glide.
Otherwise, use the :ref:`getting_started/demo_scripts:`configure_cleanup`_` demo or the :ref:`getting_started/demo_scripts:`set_ip_method`_` and :ref:`getting_started/demo_scripts:`set_manual_ip`_` demos.

Camera Serial Number
--------------------

The setup steps below depend on which cameras your follower arms use.
RealSense cameras work with either the RealSense interface or the OpenCV interface, while ZED cameras require the ZED interface.

Camera serial numbers are required to uniquely identify each camera connected to your system.
You will pass the cameras as a dictionary argument using ``--robot.cameras``.

The dictionary will look like this for two cameras:

.. tabs::
    .. group-tab:: ZED Interface

        .. code-block:: bash

            --robot.cameras="{
                cam_main: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                cam_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30}
            }"

    .. group-tab:: RealSense Interface

        .. code-block:: bash

            --robot.cameras="{
                cam_main: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                cam_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
            }"

    .. group-tab:: OpenCV Interface

        .. code-block:: bash

            --robot.cameras="{
                cam_main: {type: opencv, index_or_path: 8, width: 640, height: 480, fps: 30},
                cam_wrist: {type: opencv, index_or_path: 10, width: 640, height: 480, fps: 30}
            }"

We will look at setting up the specific camera types in more detail below.

.. tabs::

    .. group-tab:: ZED Interface

        #.  To find the serial number of the ZED cameras, run the following utility inside your lerobot venv:

            .. code-block:: bash

                uv run lerobot-find-zed-cameras

            .. TODO(@schromya): Add example output, introduced by "The output will look something like this:"

        #.  Find all your camera serial numbers and put them in the appropriate dictionary item as specified above.

    .. group-tab:: RealSense Interface

        #.  Open realsense-viewer

            .. code-block:: bash

                realsense-viewer

            .. note::

                If realsense-viewer is not already installed on your machine, follow `these steps on the librealsense GitHub repository <https://github.com/IntelRealSense/librealsense/blob/master/doc/distribution_linux.md>`_  to install ``librealsense2-utils``.

        #.  Plug in a single camera and check the sidebar for its entry.
            If it does not show up in the side bar, click Add Source and find the Intel RealSense D405 in the drop down.

            .. note::

                Troubleshooting: If the camera does not show up in the sidebar after plugging it in, try a hardware reset.

        #.  Click on Info for the camera, find the Serial Number, and copy it.

            .. image:: images/rsviewer_serialno2.png
                :alt: Realsense Viewer
                :align: center

            .. note::

                You can also find your cameras using the command

                .. code-block:: bash

                    uv run lerobot-find-cameras realsense

                .. code-block:: bash

                    --- Detected Cameras ---
                    Camera #0:
                    Name: Intel RealSense D405
                    Type: IntelRealSense
                    Id: 0123456789
                    Serial Number: 0123456789
                    Firmware Version:

        #.  Check the saved output in :guilabel:`outputs/captured_images` to identify which serial number corresponds to which physical camera:

            .. code-block:: bash

                realsense__0123456789.png
                [...]
                realsense__1123456789.png
                realsense__2123456789.png
                [...]
                realsense__3123456789.png

        #.  Put the camera serial number in the appropriate dictionary item as specified above.

        #.  Repeat for the rest of the cameras.

        .. note::

            For best practices on multi-camera setups, refer to `Multi-Camera configurations - D400 Series Stereo Cameras <https://dev.realsenseai.com/docs/multiple-depth-cameras-configuration>`_ .

    .. group-tab:: OpenCV Interface

        The `OpenCVCamera <https://github.com/huggingface/lerobot/tree/main/src/lerobot/cameras/opencv/>`_ class in the original lerobot repository allows you to record frames from most cameras using the `opencv2 <https://docs.opencv.org>`_ library.
        For more details on compatibility, see `Video I/O with OpenCV Overview <https://docs.opencv.org/4.x/d0/da7/videoio_overview.html>`_.

        #.  To find the camera indices, run the following utility script, which will save a few frames from each detected camera:

            .. code-block:: bash

                uv run lerobot-find-cameras opencv

            The output will look something like this if you have two cameras connected:

            .. code-block:: bash

                --- Detected Cameras ---
                Camera #0:
                Name: OpenCV Camera @ /dev/video10
                Type: OpenCV
                Id: /dev/video10
                Backend api: V4L2
                Default stream profile:
                    Format: 0.0
                    Fourcc: YUYV
                    Width: 640
                    Height: 480
                    Fps: 30.0
                --------------------
                Camera #1:
                Name: OpenCV Camera @ /dev/video14
                Type: OpenCV
                Id: /dev/video14
                Backend api: V4L2
                Default stream profile:
                    Format: 0.0
                    Fourcc: UYVY
                    Width: 640
                    Height: 480
                    Fps: 30.0

                [...]
                --------------------
                Camera #9:
                Name: OpenCV Camera @ /dev/video8
                Type: OpenCV
                Id: /dev/video8
                Backend api: V4L2
                Default stream profile:
                    Format: 0.0
                    Fourcc: UYVY
                    Width: 640
                    Height: 480
                    Fps: 30.0
                --------------------

                Finalizing image saving...
                Image capture finished. Images saved to outputs/captured_images

        #. Check the saved images in :guilabel:`outputs/captured_images` to identify which camera index corresponds to which physical camera (e.g. ``0`` for ``video0`` or ``1`` for ``video1``):

            .. code-block:: bash

                opencv__dev_video6.png
                [...]
                opencv__dev_video10.png
                opencv__dev_video12.png
                opencv__dev_video18.png
                [...]
                opencv__dev_video24.png

            .. note::

                Some cameras may take a few seconds to warm up, and the first frame might be black or green.

            .. note::

                **Multiple Color Streams on Intel RealSense D405 (OpenCV Behavior)**
                
                When using the Intel® RealSense™ D405, you may observe two different "color" images in OpenCV: one bright and natural-looking, and another slightly dull. 
                This behavior is expected and results from the D405's internal hardware architecture.
                
                **Internal Camera Architecture**
                
                The D405 contains:
                
                - A stereo depth module (D401) with left and right global shutter imagers
                - A dedicated RGB sensor (OmniVision OV9782)
                - An onboard Image Signal Processor (ISP) for RGB processing
                
                The camera exposes multiple video streams as separate UVC endpoints:
                
                - **UYVY (Left Stereo Imager)** - Originates from the stereo depth sensor, optimized for depth matching (not color accuracy), limited color fidelity, appears flatter or duller
                - **YUY2 (RGB Sensor OV9782 via ISP)** - Comes from the dedicated RGB sensor, processed through the ISP (white balance, demosaicing, color correction, gamma, exposure control), produces a bright, natural-looking image
                
                **Visual Comparison:**
                
                .. list-table::
                   :widths: 50 50
                   
                   * - .. figure:: images/left_stereo_imager_uyvy.png
                          :alt: UYVY - Left Stereo Imager (dull appearance)
                          :align: center
                          
                          UYVY stream from left stereo imager (dull appearance)
                     
                     - .. figure:: images/rgb_sensor_yuy2.png
                          :alt: YUY2 - RGB Sensor via ISP (bright, natural)
                          :align: center
                          
                          YUY2 stream from RGB sensor via ISP (bright, natural)
                
                **Which Stream Should Be Used?**
                
                For robotics, object detection, visual servoing, and color-based processing: **Use the brighter YUY2 stream** (RGB sensor OV9782 via ISP). 
                The UYVY stream is primarily useful for stereo debugging or low-level inspection of the depth imager.
                
                Review the captured images in ``outputs/captured_images`` and select the video index that provides the bright, natural-looking YUY2 RGB stream.

        #. Find all the camera indices and put them in the appropriate dictionary items as specified above.
