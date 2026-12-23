================================
Training and Evaluating a Policy
================================

Training a Policy
=================

To train a policy to control your robot, use the ``lerobot-train`` script.
A few arguments are required.
Replace ``<dataset-id>`` with the ID of your recorded dataset, which includes the timestamp added during recording (e.g. ``widowxcore-cube-pickup_20261223_143000``).
Here is an example command:

.. tabs::

    .. group-tab:: Left Glide - Core

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_widowxcore-cube-pickup \
                --job_name=act_trossen_widowxcore-cube-pickup \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Left Glide - Pro

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_widowxpro-cube-pickup \
                --job_name=act_trossen_widowxpro-cube-pickup \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Core Workbench

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_bimanual-widowxcore-handover-cube \
                --job_name=act_trossen_bimanual-widowxcore-handover-cube \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Pro Workbench

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_bimanual-widowxpro-handover-cube \
                --job_name=act_trossen_bimanual-widowxpro-handover-cube \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Rivet

        Make sure the Cockpit has a wired Ethernet connection with the Rivet.

        .. TODO(@schromya): Link to the Rivet wired teleoperation setup

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_rivet-pick-and-place \
                --job_name=act_trossen_rivet-pick-and-place \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Solo

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_ai_solo_test \
                --job_name=act_trossen_ai_solo_test \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Stationary

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_ai_stationary_test \
                --job_name=act_trossen_ai_stationary_test \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Mobile

        .. code-block:: bash

            uv run lerobot-train \
                --dataset.repo_id=${HF_USER}/<dataset-id> \
                --policy.type=act \
                --output_dir=outputs/train/act_trossen_ai_mobile_test \
                --job_name=act_trossen_ai_mobile_test \
                --policy.device=cuda \
                --wandb.enable=true \
                --policy.repo_id=${HF_USER}/my_policy

Explanation of the Command
--------------------------

#. We provided the dataset using ``--dataset.repo_id=${HF_USER}/<dataset-id>``.
#. We specified the policy with ``--policy.type=act``, which loads configurations from `configuration_act.py <https://github.com/Interbotix/lerobot/blob/trossen-ai/lerobot/common/policies/act/configuration_act.py>`_.
   This policy will automatically adapt to the number of motor states, motor actions, and cameras recorded in your dataset.
#. We set ``--policy.device=cuda`` to train on an NVIDIA GPU.
   If using Apple Silicon, you can replace it with ``--policy.device=mps``.
#. We enabled Weights & Biases logging using ``--wandb.enable=true`` for visualizing training plots.
   This is optional, but if used, ensure you're logged in by running:

    .. code-block:: bash

        wandb login

.. note::

    Training will take several hours.
    Checkpoints will be saved in: :guilabel:`outputs/train/act_trossen_ai_xxxxx_test/checkpoints`.

To resume training from a checkpoint, below is an example command to resume from last checkpoint of the trossen_ai_xxxxxxx_test policy:

    .. code-block:: bash

        uv run lerobot-train \
            --config_path=outputs/train/trossen_ai_xxxxxxx_test/checkpoints/last/pretrained_model/train_config.json \
            --resume=true

Training Pipeline Configuration
-------------------------------

The training pipeline can be configured using the following parameters:

- ``--dataset``: Configuration for the dataset.
- ``--env``: Configuration for the environment. Can be ``None``.
- ``--policy``: Configuration for the pre-trained policy. Can be ``None``.
- ``--job_name``: Name of the job. Can be ``None``.
- ``--device``: Device to use for training (e.g., ``cuda``, ``cpu``, ``mps``).
- ``--steps``: Number of training steps to run.
- ``--batch_size``: Batch size for training.
- ``--eval_freq``: Frequency of evaluation during training.
- ``--save_checkpoint``: Whether to save checkpoints during training.
- ``--wandb``: Configuration for Weights & Biases logging.

.. note::

    For additional configuration options, use the command below to see all available command line arguments:

    .. code-block:: bash

            uv run lerobot-train --help

Evaluating Your Policy
======================

You can evaluate your trained policy on your robot using the script below:

.. tabs::

    .. group-tab:: Left Glide - Core

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=widowxcore_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30}
                    }" \
                --robot.staged_positions='[0, 0, 0, 0, 0, -0.785, 0]' \
                --display_data=false \
                --task="Grab the cube" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Left Glide - Pro

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=widowxpro_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras="{
                    cam_main: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30}
                    }" \
                --robot.staged_positions='[0, 0, 0, 0, 0, -0.785, 0]' \
                --display_data=false \
                --task="Grab the cube" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Core Workbench

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=bi_widowxcore_follower_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=bimanual_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --display_data=false \
                --task="Grab and handover the red cube to the other arm" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Pro Workbench

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=bi_widowxpro_follower_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=bimanual_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --display_data=false \
                --task="Grab and handover the red cube to the other arm" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Cockpit - Rivet

        Make sure the Cockpit has a wired Ethernet connection with the Rivet.

        .. TODO(@schromya): Link to the Rivet wired teleoperation setup

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=rivet_widowxpro_robot \
                --robot.left_arm_ip_address=192.168.1.4 \
                --robot.right_arm_ip_address=192.168.1.5 \
                --robot.id=rivet_follower \
                --robot.cameras="{
                    cam_high: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_left_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    cam_right_wrist: {type: zed, serial_number: 12345678, resolution: HD1200, width: 1920, height: 1200, fps: 30},
                    }" \
                --display_data=false \
                --task="Pick and place the object" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Solo

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=widowxai_follower_robot \
                --robot.ip_address=192.168.1.4 \
                --robot.id=follower \
                --robot.cameras='{
                    cam_main: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
                    }' \
                --display_data=false \
                --task="Grab the cube" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Stationary

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=bi_widowxai_follower_robot \
                --robot.left_arm_ip_address=192.168.1.5 \
                --robot.right_arm_ip_address=192.168.1.4 \
                --robot.id=bimanual_follower \
                --robot.cameras='{
                    cam_high: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_low: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_left_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_right_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
                    }' \
                --display_data=false \
                --task="Grab and handover the red cube to the other arm" \
                --policy.path=${HF_USER}/my_policy

    .. group-tab:: Trossen AI Mobile

        .. code-block:: bash

            uv run lerobot-rollout \
                --robot.type=mobileai_robot \
                --robot.left_arm_ip_address=192.168.1.5 \
                --robot.right_arm_ip_address=192.168.1.4 \
                --robot.id=mobile_follower \
                --robot.cameras='{
                    cam_high: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_left_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30},
                    cam_right_wrist: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
                    }' \
                --display_data=false \
                --task="Pick and place the object" \
                --policy.path=${HF_USER}/my_policy

.. tip::

    The policy runs until you press :kbd:`CTRL+C` in the terminal.
    To stop automatically, set a time limit in seconds with ``--duration`` (e.g. ``--duration=60``).

.. note::

    If the arms move violently during evaluation because of the policy, you can smooth out the motion by increasing the motion duration.
    You can do this by setting a higher multiplier using the following command-line argument:
    ``--robot.min_time_to_move_multiplier=6.0``

    This value controls the time to reach each goal as ``min_time_to_move = multiplier / fps``.
    Lower values result in quicker but potentially jerky movement; higher values improve smoothness but increase lag.
    A good starting value is ``3.0``.

Key Differences from Training Data Recording
--------------------------------------------

#. Script:

    - Evaluation uses ``lerobot-rollout`` instead of ``lerobot-record``, which only collects data and does not run policies.
    - The task is set with ``--task`` instead of ``--dataset.single_task``.

#. Policy Checkpoint:

    - The command includes ``--policy.path``, which specifies the path to the trained policy checkpoint (e.g., :guilabel:`outputs/train/<job-name>/checkpoints/last/pretrained_model`).
    - If you uploaded the model checkpoint to Hugging Face Hub, you can also specify it as: ``--policy.path=${HF_USER}/my_policy``.

#. Recording:

    - By default, ``lerobot-rollout`` runs the policy without recording a dataset.
    - To record evaluation episodes, add ``--strategy.type=episodic`` and ``--dataset.repo_id=${HF_USER}/rollout_<dataset-name>``, and replace ``--task`` with ``--dataset.single_task``.
    - The dataset name must begin with ``rollout_`` to indicate that it was recorded while running a policy.

Evaluating VLA Policies
=======================

The examples above evaluate an **ACT** policy, which the lean base install (:doc:`setup`) runs directly.
**VLA policies (π₀, π₀.₅, SmolVLA) need extra dependencies** (``transformers``/``peft``) that the base install omits.

If you cloned and synced ``lerobot_trossen``, layer the extras at run time by prefixing the command with ``uv run --with "lerobot[pi]>=0.6.0"`` (use ``[smolvla]`` for SmolVLA):

.. code-block:: bash

    uv run --with "lerobot[pi]>=0.6.0" lerobot-rollout \
        --robot.type=widowxai_follower_robot \
        --robot.ip_address=192.168.1.4 \
        --robot.id=follower \
        --robot.cameras='{
            cam_main: {type: intelrealsense, serial_number_or_name: "0123456789", width: 640, height: 480, fps: 30}
            }' \
        --display_data=false \
        --task="Grab the cube" \
        --policy.path=${HF_USER}/my_pi05_policy

If you use your own project (:doc:`use_in_your_project`) and declared the ``pi`` / ``smolvla`` extras there, omit the ``--with "lerobot[pi]>=0.6.0"`` prefix and run ``lerobot-rollout`` directly.

.. note::

    Synchronous evaluation with ``lerobot-rollout`` runs the policy in the robot control loop, which large VLAs are often too slow for.
    For responsive on-robot VLA evaluation, prefer the :doc:`async_inference` flow, which runs the policy in a separate server process.
