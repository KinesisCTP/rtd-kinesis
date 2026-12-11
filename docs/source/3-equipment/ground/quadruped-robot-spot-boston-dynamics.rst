.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: 04c98a0d-3984-44dd-8960-a9ef8abdfa6b

========================================
Quadruped Robot - Spot - Boston Dynamics
========================================

.. container:: equipment-kicker

   Boston Dynamics · Spot

.. figure:: ../../_static/images/99_spot-boston-dynamics.jpg
   :alt: Quadruped Robot - Spot - Boston Dynamics
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Quadruped Robot - Spot - Boston Dynamics

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - Boston Dynamics
   * - **Model**
     - Spot
   * - **Equipment class**
     - Ground Robot
   * - **Location**
     - C3.B2.029.E (KINESIS CTP)
   * - **Quantity**
     - 1
   * - **Status**
     - Active


Overview
--------

The Boston Dynamics Spot is a legged, mobile ground robot used for remote inspection, data collection, and autonomous navigation in indoor and outdoor environments. It can be driven manually with a tablet controller or operated programmatically via the Spot API, and supports a variety of sensor and equipment payloads mounted on its back.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Standing dimensions**
     - L 1100 x W 500 x H 610 mm
   * - **Weight**
     - 33.8 kg
   * - **Degrees of freedom**
     - 12
   * - **Mobility**
     - Legged
   * - **Maximum speed**
     - 1.6 m/s
   * - **Operating environment**
     - Indoor and outdoor
   * - **Total mounted-payload limit**
     - 14 kg
   * - **Battery energy capacity**
     - 564 Wh
   * - **Battery life**
     - 90 min
   * - **Ingress protection**
     - IP54
   * - **Operating temperature**
     - -20 to 45 °C
   * - **Stereo camera pairs**
     - 5
   * - **Built-in optical coverage**
     - 360 °
   * - **Built-in depth range**
     - 2 m

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **Body perception cameras**: five stereo camera systems (front-left, front-right, left, right, rear) for obstacle avoidance, fiducial detection, and navigation (`manufacturer page <https://dev.bostondynamics.com/docs/concepts/about_spot>`__)

  - Greyscale fisheye imaging, stereo depth, and Class 1 infrared pattern projection
  - 360° horizontal optical coverage; depth field of view approximately 90° per camera
  - Depth range approximately 2 m (Spot Instructions for Use v2.2.0)
  - Requires more than 2 lux of ambient light

- **Spot EAP 2 LiDAR: Velodyne VLP-16**: part of the Spot EAP 2 (Enhanced Autonomy Payload) for LiDAR-assisted localization and Autowalk navigation in large or visually sparse spaces (`manufacturer page <https://ouster.com/products/hardware/vlp-16>`__)

  - 16 channels; 360° horizontal x 30° vertical field of view
  - Up to 100 m range; ±3 cm accuracy
  - Up to approximately 600,000 points/s; 5 to 20 Hz rotation

- **Spot EAP 2 computer: Spot CORE I/O**: onboard computer for autonomy, data processing, and custom applications (`manufacturer page <https://bostondynamics.com/products/payload/spot-eap-2/>`__)

  - NVIDIA Jetson Xavier NX: 6-core ARM CPU, 384-core Volta GPU with 48 Tensor cores, 16 GB memory
  - 512 GB SSD
  - Gigabit Ethernet (2-port switch), 2x USB 3.1, USB-C
  - Regulated payload power: 24 V / 50 W, 12 V / 50 W, 5 V / 30 W
  - IP54

- **Payload interface**: two mirrored payload ports on the back and M5 T-slot mounting rails

  - Up to 150 W per port, with Ethernet data
  - 14 kg total mounted-payload limit for all attachments together



**Optional and interchangeable payloads**

- **Spot GXP (General Expansion Payload), two in the lab**: mounts on a payload port and breaks out regulated power and Ethernet for custom sensors and computers (`manufacturer page <https://bostondynamics.com/products/payload/spot-gxp/>`__)

  - Regulated 5 V, 12 V and 24 V outputs (12 V / 24 V up to 150 W; 5 V up to 10 W)
  - RJ45 Ethernet and HD15 power connector
  - 5 V TTL PPS time-sync output
  - 430 g


**Compatible payload equipment**

- :doc:`Acoustic Imager - SV600 - Fluke </3-equipment/sensors/acoustic-imager-sv600-fluke>`
- :doc:`LiDAR Mapping Payload - Hovermap ST - Emesent </3-equipment/sensors/lidar-mapping-payload-hovermap-st-emesent>`
- :doc:`Thermal/Visual Camera - WIRIS Pro SC - Workswell </3-equipment/sensors/thermalvisual-camera-wiris-prosc-workswell>`

.. note::

   Payloads are not tied to a single platform. Depending on project needs, most KINESIS sensors and payloads can be adapted to this platform with custom mounting, power, and data integration. Contact the KINESIS team to scope an integration.

Standards & ratings
-------------------

.. list-table::
   :class: equipment-standards-table
   :widths: 18 22 22 22 16
   :header-rows: 1

   * - Area
     - Standard
     - Applies to
     - Rating or result
     - Basis
   * - Environment
     - IEC 60529
     - Spot robot
     - IP54 (`Boston Dynamics Spot specifications <https://bostondynamics.com/wp-content/uploads/2020/10/spot-specifications.pdf>`__)
     - Manufacturer rating
   * - Environment
     - Operating limits
     - Spot robot (our 2020-2021 serial numbers)
     - -20 to 45 °C; up to 99% relative humidity, non-condensing (newer serial numbers are rated to 55 °C) (`Boston Dynamics Spot specifications (2019 edition) <https://bostondynamics.com/wp-content/uploads/2020/05/spot-spec-sheet.pdf>`__)
     - Manufacturer rating

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Remote teleoperation for indoor/outdoor inspection
2. Autonomous or semi-autonomous navigation with obstacle avoidance
3. Data collection with mounted sensors (cameras, LiDAR, thermal imagers)
4. Recording and replaying missions (Autowalk) with data capture actions
5. Payload-based inspection tasks using the Spot API

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- Spot tablet controller app
- Spot API

Development repositories
------------------------

- `KinesisCTP/spot-sdk <https://github.com/KinesisCTP/spot-sdk>`_ — KinesisCTP fork of the Boston Dynamics Spot SDK for developing Spot applications and payloads.

Safety & operating limits
-------------------------

**Access and operational conditions**

- Access restricted to trained and authorised personnel. Minimum 3 m clearance around the robot must be maintained during all operations.

**Approved operating area**

- KINESIS CTP Lab and its designated KINESIS controlled operating areas.

Operations outside the approved area require a submitted and approved
`Robotics Review Committee (RRC) Mission Review Form <https://docs.google.com/forms/d/e/1FAIpQLSdj0OyfnCpAIcmQqXW_oNY_B6kJzBgunmGXpXxznvEGFAQ2Ew/viewform>`_ before the experiment begins.

Keywords
--------

``mobile robot`` · ``quadruped`` · ``ground robot`` · ``inspection`` · ``indoor`` · ``outdoor`` · ``autonomous`` · ``Spot`` · ``legged`` · ``LiDAR``


.. include:: /_includes/contact-lab-manager.inc
