.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: 6d14d3a9-820d-4940-afba-fba4b0b2a57e

=============================================
LiDAR Mapping Payload - Hovermap ST - Emesent
=============================================

.. container:: equipment-kicker

   Emesent · Hovermap ST

.. figure:: ../../_static/images/367_hovermap-emesent.jpg
   :alt: LiDAR Mapping Payload - Hovermap ST - Emesent
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   LiDAR Mapping Payload - Hovermap ST - Emesent

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - Emesent
   * - **Model**
     - Hovermap ST
   * - **Equipment class**
     - 3D Scanning
   * - **Location**
     - C3.B2.029.E (KINESIS CTP)
   * - **Quantity**
     - 1
   * - **Status**
     - Active


Overview
--------

The Emesent Hovermap ST is a mobile, spinning 360° LiDAR mapping payload that captures 3D point clouds while using onboard SLAM to localise itself in GPS-denied environments. It can be operated handheld, mounted to a robot, or flown under compatible drones to map indoor, outdoor, and underground spaces for surveying and digital-twin generation.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Sensing modalities**
     - LiDAR, RGB
   * - **Capture rate**
     - Up to 300,000 points/s single-return; up to 600,000 points/s dual-return
   * - **Minimum range**
     - 0.4 m
   * - **Maximum range**
     - 100 m
   * - **Distance accuracy**
     - ±30 mm
   * - **Mapping accuracy**
     - ±20 mm general; ±15 mm typical indoor and underground
   * - **Field of view**
     - 360 x 290 °
   * - **Ingress protection**
     - IP65
   * - **Storage**
     - 512 GB (approximately 8 hours of sensor data)
   * - **Interfaces**
     - USB 3.0
   * - **Mobility**
     - Handheld, Robot-mounted, Drone-mount
   * - **SLAM capable**
     - Yes
   * - **Operating environment**
     - Indoor and outdoor
   * - **Weight**
     - 1.6 kg
   * - **Output formats**
     - .las, .laz, .ply, .dxf, .e57

.. note::

   This payload is not tied to a single platform. Depending on project needs, it can be adapted to other KINESIS robots, vehicles, or drones with custom mounting, power, and data integration. Contact the KINESIS team to scope an integration.

Typical workflows
-----------------

1. Handheld walking scans for indoor mapping
2. Robot-mounted mapping in GPS-denied environments
3. Drone-mounted mapping (indoor, underground, and outdoor asset scans)
4. Processing and merging scans into dense point clouds in Emesent Aura

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- Emesent Commander
- Emesent Aura

Development repositories
------------------------

- `KinesisCTP/hovermap-st <https://github.com/KinesisCTP/hovermap-st>`_ — KINESIS Hovermap ST integration workspace: containerized ROS 1 Noetic driver (ros1-noetic branch), KINESIS-authored native ROS 2 Jazzy adapter (ros2-jazzy branch), and a ROS-free local stdio MCP server over the device HTTP API (direct-api branch; connected-device acceptance pending).

Safety & operating limits
-------------------------

**Access and operational conditions**

- Operations occur mainly inside the KINESIS CTP Lab with occasional outdoor field demonstrations. Only trained operators may connect power, start scans, or mount the unit on drones or vehicles.

Related equipment & documentation
---------------------------------

- **Compatible equipment:** :doc:`Drone - Matrice 300 RTK - DJI </3-equipment/aerial/drone-matrice-300-rtk-dji>`
- **Compatible equipment:** :doc:`Quadruped Robot - Spot - Boston Dynamics </3-equipment/ground/quadruped-robot-spot-boston-dynamics>`
- **Compatible equipment:** :doc:`Quadruped Robot with Arm - Spot - Boston Dynamics </3-equipment/ground/quadruped-robot-with-arm-spot-boston-dynamics>`

Keywords
--------

``lidar`` · ``3d scanning`` · ``UAV mapping`` · ``SLAM`` · ``drone-mount`` · ``indoor`` · ``outdoor`` · ``point cloud`` · ``Hovermap`` · ``mine mapping``


.. include:: /_includes/contact-lab-manager.inc
