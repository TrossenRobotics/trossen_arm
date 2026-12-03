==============
Rivet Software Setup
==============

This section walks you through connecting to the Rivet's network.

.. contents::
    :local:

What You Need
=============

To get started, please make sure you have gone through the :doc:`/getting_started/rivet_hardware_setup`.

Rivet Networks
==============
The Rivet has several wired and wireless networks:

.. list-table::
    :header-rows: 1
    :widths: auto

    * - Network
      - Devices
      - Reach it from
    * - ``192.168.2.0/24``
      - The computer.
      - The external ethernet port. [TODO(@schromya): Picture]
    * - ``192.168.1.0/24``
      - The computer and the two follower arms
      - N/A (internal to the robot)
    * - ``192.168.5.0/24``
      - The computer, the two Glides, and the Cockpit
      - The Rivet's own wireless hotspot.

TODO(@schromya): Add in SSH and connection instructions.

Driver
======================

The Trossen Base driver is already installed on the Rivet's computer.

Build System and Dependencies
-----------------------------

The Trossen Base C++ driver is distributed from a build on Ubuntu 20.04 that links to glibc 2.31.
It is provided as a static library and is statically linked to the following libraries:

TODO(@schromya): List the libraries.

Python wheels are built for Python 3.10 ~ Python 3.13.

Python
------

To install and use the Python driver, follow these steps.

#.  Set up a virtual environment (optional)

    Some of the popular package and environment management tools are listed below.
    Please setup one that suits your needs.

    -   `uv <https://docs.astral.sh/uv/>`_
    -   `venv <https://docs.python.org/3/library/venv.html>`_
    -   `virtualenv <https://virtualenv.pypa.io/en/latest/>`_
    -   `conda <https://docs.conda.io/projects/conda/en/stable/user-guide/getting-started.html>`_

#.  Install the driver

    .. code-block:: bash

        pip install trossen-base
    If you are using `uv <https://docs.astral.sh/uv/>`_, add it to your project instead:

    .. code-block:: bash

        uv add trossen-base
#.  Run a script

    .. code-block:: bash

        python3 my_script.py

C++
---

TODO(@schromya): Update this section.

To install and use the C++ driver, follow these steps.

#.  Clone the repository

    .. code-block:: bash

        git clone https://github.com/TrossenRobotics/trossen_base.git

#.  Install the driver

    .. code-block:: bash

        cd trossen_base
        mkdir build
        cd build
        cmake .. [-DCMAKE_INSTALL_PREFIX=/path/to/install]
        make install

    If the ``CMAKE_INSTALL_PREFIX`` argument is specified, the driver will be installed locally.

    -   static library and cmake configurations: ``/path/to/install/lib``
    -   header files: ``/path/to/install/include``.

    Otherwise, the driver will be installed in the default locations.

    -   static library and cmake configurations: ``/usr/local/lib``
    -   header files: ``/usr/local/include``.

#.  Build a script

    Here is the file structure of a minimal CMake project.

    .. code-block:: bash

        my_project/
        ├── CMakeLists.txt
        └── my_script.cpp

    The `CMakeLists.txt` file should have the following content.

    .. code-block:: cmake

        cmake_minimum_required(VERSION 3.10)

        # Set the project name and version
        project(my_project VERSION 1.0)

        # Specify the C++ standard
        set(CMAKE_CXX_STANDARD 17)
        set(CMAKE_CXX_STANDARD_REQUIRED True)

        # Find the libtrossen_base package
        find_package(libtrossen_base REQUIRED)

        # Add the executable for the test
        add_executable(my_script my_script.cpp)

        # Link the libtrossen_base library to the executable
        target_link_libraries(my_script PRIVATE libtrossen_base)

        # Install the executable
        install(TARGETS my_script DESTINATION bin)

    Build the project.

    .. code-block:: bash

        cd my_project
        mkdir build
        cd build
        cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/install
        make install

    Run the executable.

    .. code-block:: bash

        ./path/to/install/bin/my_script



Video Overview
==============

TODO(@schromya)

What's Next
===========

After setting up the software, let's :doc:`configure </getting_started/configuration>` the arm for your specific application.
If your driver and Arm Controller firmware versions do not match, see :doc:`firmware_upgrade` first.
