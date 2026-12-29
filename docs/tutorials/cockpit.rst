=======
Cockpit
=======

Powering on the Cockpit
=======================

#.  Plug in the Cockpit to a wall outlet using the power cable.
#.  Turn on the Cockpit's power switch.
    The switch will light up green and the screen will turn on.
#.  Turn on the left and right Glides' power switches.
    Each Glide's LEDs turn on.

.. figure:: cockpit/images/cockpit_power_on.png
    :align: center
    :width: 461px
    :alt: Power cables and switches for Cockpit and Glide

    Power cables and switches for Cockpit and Glide.

Connecting to the Cockpit
=========================
Below are the default Cockpit credentials.
We recommend changing the password after initial setup.

.. list-table::
    :align: center
    :header-rows: 1

    * - Computer
      - Username
      - Password
    * - Raspberry Pi 5
      - ``trossen``
      - ``trossen``

The easiest way to access the Raspberry Pi in the Cockpit is to connect a keyboard to the Cockpit's external USB-A port and view the terminal on the Cockpit's screen.
It will let you enter the above username and password to access the command line.

.. figure:: cockpit/images/cockpit_ports.png
    :align: center
    :width: 543px
    :alt: USB-A and HDMI ports on the Cockpit

    USB-A port to optionally connect a keyboard and HDMI port to connect a secondary monitor.

Alternatively, if you need to SSH into the Pi, see the :ref:`instructions below <tutorials/cockpit:Wired Network>`.

Networking
==========


Access Point
^^^^^^^^^^^^

The Cockpit's Pi hosts its own wireless access point (AP) on its ``wlan_intel`` interface.
This network does not route to the internet.

The Pi also forwards traffic between its wired interface, ``eth0``, and the AP.
As a result, devices that join the AP can reach the Glides directly, as long as the Glides are on the AP's ``192.168.5.0/24`` subnet.
For example, if the left Glide's IP address is ``192.168.5.2``, the right Glide's is ``192.168.5.3``, and the Pi's is ``192.168.5.1``, any device on the AP can ping all three addresses.

.. list-table::
    :align: center
    :header-rows: 1

    * - Description
      - Value
    * - Name
      - ``cockpit-XXX``, where ``XXX`` depends on your Cockpit's hostname (for example, ``cockpit-008``).
    * - Password
      - ``trossenrobotics``
    * - Netmask
      - ``192.168.5.0/24``
    * - Security
      - WPA2
    * - Band
      - 5 GHz

To access the Cockpit through this network, join the ``cockpit-XXX`` AP network using your computer.
This network provides DHCP, so you do not need to assign your computer a static IP address.
Then connect via SSH using the :ref:`default credentials <tutorials/cockpit:Connecting to the Cockpit>`:

.. code-block:: bash

    ssh trossen@192.168.5.1

.. note::

    If the AP is not up, you can run ``wifi-mode ap`` on the Cockpit's computer (e.g. with a keyboard) to start the access point.

Wired Network
^^^^^^^^^^^^^

The Cockpit has a single wired network.

.. list-table::
    :align: center
    :header-rows: 1

    * - Description
      - Value
    * - Name
      - ``eth0``
    * - Netmask
      - ``eth0`` takes the same netmask as the wireless ``wlan_intel`` network since it forwards traffic.
    * - Carries
      - The computer and both Glides.
    * - Reach it from
      - The user Ethernet port.

Below are the steps to SSH into the Pi via Ethernet:

#.  You will need to know the Pi's IP address.
    The IP address shows up on the command line in the screen.
    For example, this shows that the Pi has an IP of ``192.168.5.50``:

    .. code-block:: text

        Debian GNU/Linux 13 cockpit-007 tty1
        My IP address is 192.168.5.50 fe80::b644:5b55:2d98:db6f

    If the command line is not showing the IP address, you can also use a keyboard connected to the Cockpit and run ``wifi-mode status`` and look at the IP under ``eth0`` interface.

#.  After you have attained the Pi's IP, set your machine's IP to a unique IP on the same ``/24`` subnet.
    For example, if the Pi's IP is ``192.168.5.50``, then you can set your machine's IP to ``192.168.5.101``.

    .. code-block:: bash

        # Find your machine's wired interface name (often called eth0, enp..., en..., etc.)
        ip -br link

        # Set a static IP for that interface.
        sudo ip addr add <YOUR_IP>/24 dev <YOUR_INTERFACE>
        sudo ip link set <YOUR_INTERFACE> up

#.  Next, connect your machine via Ethernet to the Cockpit's Ethernet port.

    .. figure:: cockpit/images/cockpit_ethernet.png
        :align: center
        :width: 409px
        :alt: Cockpit Ethernet port

        Cockpit Ethernet port.

#.  Finally, SSH into the Cockpit with the Pi's IP address.
    Enter the Pi's password when prompted (see :ref:`tutorials/cockpit:Connecting to the Cockpit`):

    .. code-block:: bash

        # For example: ssh trossen@192.168.5.50
        ssh trossen@<PI_IP>

Existing Wireless Network
^^^^^^^^^^^^^^^^^^^^^^^^^

The Cockpit's Pi forwards all wired traffic from ``eth0`` to the wireless network on ``wlan_intel``.
As a result, any Glides on the same subnet as the Pi show up as devices on whatever wireless network ``wlan_intel`` is connected to.
For example, say the left Glide's IP address is ``192.168.5.2``, the right Glide's is ``192.168.5.3``, and the Pi's is ``192.168.5.50``.
If the Pi is connected to a wireless network, any other device on that network's ``192.168.5.0/24`` subnet can ping all three addresses.

.. note::

    The Pi can get a dynamic IP address from a wireless network's DHCP server, but the Glides cannot.
    Their addresses are static on ``eth0``, and their traffic is forwarded through ``wlan_intel``, so they keep those same static addresses on your network.
    To avoid address conflicts, we recommend that you **reserve addresses for the Glides by excluding** a small range of addresses from the DHCP pool (for example, ``192.168.5.2``–``192.168.5.9``) for the Glides.
    The Pi and any other devices can still get dynamic addresses.
    Note: the Pi and the Glides must be on the same subnet and each Glide (and any other device with a static IP) must have a unique IP.

To connect the Pi to a wireless network, run the following.
It prompts you to choose a network, optionally lock to one access point (BSSID), and enter the password:

.. code-block:: bash

    wifi-mode scan

To set a static IP instead of using DHCP, add the address with its prefix (usually ``/24``):

.. code-block:: bash

    # Example: wifi-mode scan --ip 192.168.5.50/24 --gw 192.168.5.1 --dns 1.1.1.1
    wifi-mode scan --ip <YOUR_IP>/<PREFIX> --gw <YOUR_GATEWAY> --dns <YOUR_DNS>

    # Alternatively, if you already know the network's SSID (and optionally the BSSID), run:
    wifi-mode connect "<YOUR_SSID>" --bssid <YOUR_BSSID> --ip <YOUR_IP>/<PREFIX> --gw <YOUR_GATEWAY> --dns <YOUR_DNS>

Remember, if you want to re-enable the Cockpit's access point after this, run ``wifi-mode ap``.
For more command options, you can run ``wifi-mode help``.
