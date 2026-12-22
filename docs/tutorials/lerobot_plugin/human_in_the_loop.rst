=====================================
Human-in-the-Loop (DAgger) Collection
=====================================

Run a trained policy on the follower while you watch, and take over with the leader arm when it is about to fail.
Your corrections are recorded, with an ``intervention`` column marking the frames you controlled, for fine-tuning the policy.
See LeRobot's `Human-In-the-Loop Data Collection <https://huggingface.co/docs/lerobot/hil_data_collection>`_ guide for the full workflow.

Running a DAgger Session
========================

.. tabs::

    .. group-tab:: Trossen AI Solo

        .. code-block:: bash

            uv run lerobot-rollout \
                --strategy.type=dagger \
                --robot.type=widowxai_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
                }" \
                --teleop.type=widowxai_leader_teleop \
                --teleop.ip_address=192.168.1.2 \
                --teleop.id=leader \
                --policy.path=${HF_USER}/act-widowxai-cube-pickup \
                --dataset.repo_id=${HF_USER}/widowxai-cube-pickup-hil \
                --dataset.single_task="Grab the cube" \
                --strategy.num_episodes=10

    .. group-tab:: Trossen AI Stationary

        .. code-block:: bash

            uv run lerobot-rollout \
                --strategy.type=dagger \
                --robot.type=bi_widowxai_follower_robot \
                --robot.left_arm_ip_address=192.168.1.5 \
                --robot.right_arm_ip_address=192.168.1.4 \
                --robot.id=bimanual_follower \
                --robot.cameras='{
                cam_high: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                cam_low: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                cam_left_wrist: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                cam_right_wrist: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                }' \
                --teleop.type=bi_widowxai_leader_teleop \
                --teleop.left_arm_ip_address=192.168.1.3 \
                --teleop.right_arm_ip_address=192.168.1.2 \
                --teleop.id=bimanual_leader \
                --policy.path=${HF_USER}/act-bimanual-widowxai-handover-cube \
                --dataset.repo_id=${HF_USER}/bimanual-widowxai-handover-cube-hil \
                --dataset.single_task="Grab and handover the red cube to the other arm" \
                --strategy.num_episodes=10

    .. group-tab:: Trossen AI Mobile

        .. code-block:: bash

            uv run lerobot-rollout \
                --strategy.type=dagger \
                --robot.type=mobileai_robot \
                --robot.left_arm_ip_address=192.168.1.5 \
                --robot.right_arm_ip_address=192.168.1.4 \
                --robot.id=mobile_follower \
                --robot.cameras='{
                cam_high: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                cam_left_wrist: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                cam_right_wrist: {"type": "intelrealsense", "serial_number_or_name": "0123456789", "width": 640, "height": 480, "fps": 30},
                }' \
                --teleop.type=mobileai_leader_teleop \
                --teleop.left_arm_ip_address=192.168.1.3 \
                --teleop.right_arm_ip_address=192.168.1.2 \
                --teleop.id=mobile_leader \
                --policy.path=${HF_USER}/act-mobileai-pick-and-place \
                --dataset.repo_id=${HF_USER}/mobileai-pick-and-place-hil \
                --dataset.single_task="Pick and place the object" \
                --strategy.num_episodes=10

Controls
========

.. list-table::
    :header-rows: 1

    * - Key
      - Action
    * - :kbd:`Space`
      - Pause the policy (the follower holds and the leader moves itself to the follower's pose); press again to resume it.
    * - :kbd:`Tab`
      - While paused, take over (the leader is freed and the follower follows it); press again to stop and lock the leader.
    * - :kbd:`Enter`
      - Push the dataset to the Hub (corrections-only mode, the default)
    * - :kbd:`Esc`
      - Stop the session
