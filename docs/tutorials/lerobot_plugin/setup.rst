==========================
LeRobot Installation Guide
==========================

Install LeRobot
===============

.. note::

    This package requires **Python ≥ 3.12** (it depends on ``lerobot >= 0.5.1``).
    ``uv`` provisions a compatible interpreter automatically, so no manual Python setup is needed.

On your computer:

#. Install uv:

    We use uv to manage Python environments and dependencies.
    Install uv for your Linux operating system from the `uv Installation Guide <https://docs.astral.sh/uv/getting-started/installation/>`_.

#. Clone LeRobot:

    .. code-block:: bash

        git clone https://github.com/TrossenRobotics/lerobot_trossen.git ~/lerobot_trossen

#. Install the trossen lerobot packages and their dependencies

    .. code-block:: bash

        cd ~/lerobot_trossen
        uv sync

#. Verify the installation

    .. code-block:: bash

        cd ~/lerobot_trossen
        uv pip list | grep lerobot

#. If your followers are using ZED cameras, you must also install the following:

    a. Install the ZED SDK `v5.4 <https://www.stereolabs.com/en-fr/developers/release/5.4>`_ or `v5.5 <https://www.stereolabs.com/en-fr/developers/release/5.5>`_.

    #. Install the additional ZED dependencies, using the extra that matches your ZED SDK version:

        .. code-block:: bash

            uv sync --extra zed-5-5   # ZED SDK 5.5
            uv sync --extra zed-5-4   # ZED SDK 5.4

    #. Verify the installation by listing your cameras: ``uv run lerobot-find-zed-cameras``.

    #. [JETSON ONLY] If you are on a Jetson, the "NEURAL" depth modes also need the ZED AI and TensorRT libraries on the library path:

        .. code-block:: bash

            export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH

#. For Trossen AI Mobile only, configure the SLATE mobile base:

    The SLATE mobile base uses a USB-Serial converter to communicate with the host computer.

    Remove ``brltty`` to prevent it from claiming the device:

    .. code-block:: bash

        sudo apt-get remove brltty

    Add your user to the ``dialout`` group:

    .. code-block:: bash

        sudo usermod -a -G dialout $USER

    Log out and log back in, or reboot your computer to apply the changes.
