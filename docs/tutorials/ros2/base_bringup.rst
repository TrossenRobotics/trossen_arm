====================
Trossen Base Bringup
====================

The Trossen Base Bringup package provides the necessary configuration and launch files to bring up the ros2_control hardware interface for the Trossen Base (i.e. Rivet).
This package allows you to control the base and lift using ROS 2.

Two different hardware interfaces are supported:

-   **Mock Hardware**: For testing and development purposes, simulating the base's behavior in RViz.
-   **Real Hardware**: For controlling the actual Trossen Base hardware.

These interfaces can be swapped by changing the ``ros2_control_hardware_type`` launch argument when launching the bringup package by switching between ``mock_components`` and ``real``.

Usage
=====

Launch File
-----------

We will first cover how to launch the mock Trossen Base hardware interface with controllers for the base and lift:

.. code-block:: bash

    source ~/ros2_ws/install/setup.bash
    ros2 launch trossen_base_bringup trossen_base.launch.py ros2_control_hardware_type:=mock_components

Several nodes are launched and can be listed with the following command:

.. code-block:: bash

    ros2 node list

You will see output similar to the following:

.. code-block:: console

    /base_controller
    /battery_state_broadcaster
    /controller_manager
    /imu_sensor_broadcaster
    /joint_state_broadcaster
    /lift_controller
    /odometry_broadcaster
    /pointcloud_to_laserscan
    /robot_state_publisher
    /rviz2
    /transform_listener_impl_570ebb765cb0
    /transform_listener_impl_5b73564cb8b0
    /trossenbasehardwareinterface

.. tabs::

    .. group-tab:: Humble

        The relevant nodes are:

        .. TODO(@schromya): When merged, link base_controller, odometry_broadcaster, battery_state_broadcaster, and trossen_base_hardware

        -   The ``controller_manager`` node is a ros2_control `Controller Manager <https://control.ros.org/humble/doc/ros2_control/controller_manager/doc/userdoc.html>`_ responsible for managing the controllers for all ros2_control hardware interfaces.
        -   The ``base_controller`` is a ``trossen_base_controllers/HolonomicController`` that allows you to send velocity commands (x, y and yaw) to the base through its ``~/cmd_vel`` topic.
        -   The ``lift_controller`` is a `velocity_controllers/JointGroupVelocityController <https://control.ros.org/humble/doc/ros2_controllers/velocity_controllers/doc/userdoc.html>`_ that allows you to send velocity commands to the lift.
        -   The ``joint_state_broadcaster`` is a `joint_state_broadcaster/JointStateBroadcaster <https://control.ros.org/humble/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html>`_ node that publishes the joint states of the base.
        -   The ``odometry_broadcaster`` is a ``trossen_base_controllers/OdometryBroadcaster`` that publishes the base's odometry and the ``odom`` → ``base_footprint`` transform.
        -   The ``imu_sensor_broadcaster`` is an `imu_sensor_broadcaster/IMUSensorBroadcaster <https://control.ros.org/humble/doc/ros2_controllers/imu_sensor_broadcaster/doc/userdoc.html>`_ that publishes the base's IMU data in the ``imu_link`` frame.
        -   The ``battery_state_broadcaster`` is a ``battery_state_broadcaster/BatteryStateBroadcaster`` that publishes the base's battery current, temperature, percentage and charging status.
        -   The `pointcloud_to_laserscan <https://github.com/ros-perception/pointcloud_to_laserscan/tree/humble>`_ node converts the lidar point cloud (``/lidar/points``) into a ``LaserScan`` on ``/scan`` for use with Nav2 and SLAM.
        -   The `robot_state_publisher <https://github.com/ros/robot_state_publisher/tree/humble>`_ node publishes the base's transforms from its URDF and joint states.
        -   The ``trossen_base_hardware`` node is created by the hardware interface to publish the lidar point cloud.

    .. group-tab:: Jazzy

        The relevant nodes are:

        .. TODO(@schromya): When merged, link base_controller, odometry_broadcaster, battery_state_broadcaster, and trossenbasehardwareinterface

        -   The ``controller_manager`` node is a ros2_control `Controller Manager <https://control.ros.org/jazzy/doc/ros2_control/controller_manager/doc/userdoc.html>`_ responsible for managing the controllers for all ros2_control hardware interfaces.
        -   The ``base_controller`` is a ``trossen_base_controllers/HolonomicController`` that allows you to send velocity commands (x, y and yaw) to the base through its ``~/cmd_vel`` topic.
        -   The ``lift_controller`` is a `velocity_controllers/JointGroupVelocityController <https://control.ros.org/jazzy/doc/ros2_controllers/velocity_controllers/doc/userdoc.html>`_ that allows you to send velocity commands to the lift.
        -   The ``joint_state_broadcaster`` is a `joint_state_broadcaster/JointStateBroadcaster <https://control.ros.org/jazzy/doc/ros2_controllers/joint_state_broadcaster/doc/userdoc.html>`_ node that publishes the joint states of the base.
        -   The ``odometry_broadcaster`` is a ``trossen_base_controllers/OdometryBroadcaster`` that publishes the base's odometry and the ``odom`` → ``base_footprint`` transform.
        -   The ``imu_sensor_broadcaster`` is an `imu_sensor_broadcaster/IMUSensorBroadcaster <https://control.ros.org/jazzy/doc/ros2_controllers/imu_sensor_broadcaster/doc/userdoc.html>`_ that publishes the base's IMU data in the ``imu_link`` frame.
        -   The ``battery_state_broadcaster`` is a ``battery_state_broadcaster/BatteryStateBroadcaster`` that publishes the base's battery current, temperature, percentage and charging status.
        -   The `pointcloud_to_laserscan <https://github.com/ros-perception/pointcloud_to_laserscan/tree/jazzy>`_ node converts the lidar point cloud (``/lidar/points``) into a ``LaserScan`` on ``/scan`` for use with Nav2 and SLAM.
        -   The `robot_state_publisher <https://github.com/ros/robot_state_publisher/tree/jazzy>`_ node publishes the base's transforms from its URDF and joint states.
        -   The ``trossenbasehardwareinterface`` node is created by the hardware interface to publish the lidar point cloud.

To further customize the trossen_base launch file at runtime, refer to the table below, or run the command below

.. code-block:: console

    ros2 launch trossen_base_bringup trossen_base.launch.py --show-args

.. csv-table::
    :file: /_data/trossen_base_bringup.csv
    :header-rows: 1
    :widths: 20, 60, 20, 20

If you also want to launch the two Pro Arm controllers along with the base, you can alternatively run the following:

.. code-block:: bash

    source ~/ros2_ws/install/setup.bash
    ros2 launch trossen_base_bringup trossen_base_with_arms.launch.py left_arm_ros2_control_hardware_type:=mock_components \
        right_arm_ros2_control_hardware_type:=mock_components base_ros2_control_hardware_type:=mock_components

To further customize the trossen_base_with_arms launch file at runtime, refer to the table below, or run the command below

.. code-block:: console

    ros2 launch trossen_base_bringup trossen_base_with_arms.launch.py --show-args

.. csv-table::
    :file: /_data/trossen_base_with_arms_bringup.csv
    :header-rows: 1
    :widths: 20, 60, 20, 20

Demo Scripts
------------

Below are a couple simple scripts to demonstrate how to control the Rivet base and lift.
Before running these, make sure that either the real or mock controllers are running using the ``trossen_base.launch.py`` or ``trossen_base_with_arms.launch.py`` file commands (as shown above).

-   Base Input/Output Demo: This demonstrates how to read and command robot state.
    The script reads one message from each topic published by ``trossen_base.launch.py`` (joint states, IMU, battery, odometry, laser scan) and prints it.
    Then drives the base forward and raises the lift briefly, stopping both afterwards.
    **As this moves the robot, make sure the area is clear.**

    .. code-block:: bash

        source ~/ros2_ws/install/setup.bash
        ros2 run trossen_base_bringup base_io_demo.py

-   Keyboard Teleoperation: This demonstrates controlling the Rivet with your keyboard.
    Once you start the script, it will print out the keyboard controls you can use to control the Rivet.

    .. code-block:: bash

        source ~/ros2_ws/install/setup.bash
        ros2 run trossen_base_bringup keyboard_teleop.py

-   Joystick Teleoperation: If you have a game controller (like a DualShock controller), connect it to your machine (i.e. to the Rivet's computer via the external USB-C port).
    Then you can run the following script to control the Rivet base and lift with the game controller.

    .. code-block:: bash

        # Run this in one terminal
        source ~/ros2_ws/install/setup.bash
        ros2 run joy game_controller_node

    .. code-block:: bash

        # Run this in a secondary terminal. This will print out the joystick controls.
        source ~/ros2_ws/install/setup.bash
        ros2 run trossen_base_bringup joystick_teleop.py

See the script sources for more details on implementation.

.. TODO(@schromya): Link the script sources when merged
