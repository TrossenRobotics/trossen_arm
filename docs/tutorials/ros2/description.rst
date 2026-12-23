=======================
Trossen Arm Description
=======================

The Trossen Arm Description package provides description files for the Trossen Arms.

Usage
=====

To visualize the Trossen Arm in RViz, you can use the following command:

.. tabs::

    .. group-tab:: Core

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=wxcore use_joint_pub_gui:=true

        .. TODO(@schromya): Replace with a screenshot of the Core. This is the Pro.

        .. image:: images/rviz_wxpro.png
            :align: center
            :alt: The WidowX Pro visualized using RViz

    .. group-tab:: Pro

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=wxpro use_joint_pub_gui:=true

        .. image:: images/rviz_wxpro.png
            :align: center
            :alt: The WidowX Pro visualized using RViz

    .. group-tab:: Heavy

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=wxheavy use_joint_pub_gui:=true

    .. group-tab:: Workbench

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=workbench use_joint_pub_gui:=true

    .. group-tab:: Rivet

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=rivet use_joint_pub_gui:=true

        .. image:: images/rviz_rivet.png
            :align: center
            :alt: The Rivet visualized using RViz

    .. group-tab:: WidowX AI

        .. code-block:: bash

            source ~/ros2_ws/install/setup.bash
            ros2 launch trossen_arm_description display.launch.py robot_model:=wxai use_joint_pub_gui:=true

        .. image:: images/rviz.png
            :align: center
            :alt: The WidowX AI visualized using RViz

This will bring up RViz with the Trossen Arm model loaded, allowing you to visualize the arm and its joints.
Setting the ``use_joint_pub_gui`` launch argument to ``true`` launches a GUI that allows users to manually control the arm's joints.

To further customize the display launch file at runtime, refer to the table below, or run the command below

.. code-block:: console

    ros2 launch trossen_arm_description display.launch.py --show-args

.. csv-table::
    :file: /_data/trossen_arm_description.csv
    :header-rows: 1
    :widths: 20, 60, 20, 20

Next Steps
==========

Now that you are able to visualize the Trossen Arm, you can proceed to the next tutorial to learn how to control the arm using ros2_control in :doc:`the Trossen Arm Bringup package<./bringup>`.
