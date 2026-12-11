.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: d97faae7-de64-45b8-ac47-8996696129c2

=================================================
Quadruped Robot with Arm - Spot - Boston Dynamics
=================================================

.. container:: equipment-kicker

   Boston Dynamics · Spot

.. figure:: ../../_static/images/100_spot-arm.png
   :alt: Quadruped Robot with Arm - Spot - Boston Dynamics
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Quadruped Robot with Arm - Spot - Boston Dynamics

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

The Boston Dynamics Spot with Spot Arm is a legged, mobile ground robot with a 6-DOF manipulator and gripper used for remote inspection and general-purpose manipulation tasks. It can be driven manually with a tablet controller or operated programmatically via the Spot API, and can perform tasks like grasping objects, turning valves, and opening doors in industrial or controlled environments.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Standing dimensions**
     - L 1100 x W 500 x H 610 mm
   * - **Weight**
     - 40.5 kg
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
   * - **Arm degrees of freedom**
     - 6
   * - **Arm length at full extension**
     - 984 mm
   * - **Arm weight including gripper**
     - 8 kg
   * - **Lift capacity**
     - Up to 11 kg at 22 °C
   * - **Continuous lift capacity**
     - 5 kg at 500 mm extension and 22 °C
   * - **Maximum vertical arm reach**
     - 1,820 mm
   * - **Gripper aperture**
     - 175 mm
   * - **Peak gripper clamp force**
     - 130 N

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **Body perception cameras**: five stereo camera systems (front-left, front-right, left, right, rear) for obstacle avoidance, fiducial detection, and navigation (`manufacturer page <https://dev.bostondynamics.com/docs/concepts/about_spot>`__)

  - Greyscale fisheye imaging, stereo depth, and Class 1 infrared pattern projection
  - 360° horizontal optical coverage; depth field of view approximately 90° per camera
  - Depth range approximately 2 m (Spot Instructions for Use v2.2.0)
  - Requires more than 2 lux of ambient light

- **Spot Arm gripper sensors**: camera and depth sensing in the gripper for remote inspection, Arm Pointing, and grasping (`manufacturer page <https://dev.bostondynamics.com/docs/concepts/arm/arm_specification>`__)

  - 4K RGB camera, 60.2° x 46.4° field of view (modes from 640 x 480 to 4208 x 3120)
  - Time-of-flight depth camera, 55.9° x 44° field of view
  - IMU and flashlight
  - Arm: 6 DOF, 984 mm reach, up to 11 kg lift (5 kg continuous at 0.5 m)

- **Gripper accessory port**: connector at the end effector for gripper-mounted payloads

  - Gigabit Ethernet
  - 50 W power
  - Camera synchronization (PPS)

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
   * - Environment
     - IEC 60529
     - Spot Arm
     - IP54; -20 to 45 °C (Spot Arm safety and operations manual)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - Spot Dock (charging dock)
     - IP54; 0 to 35 °C; for sheltered indoor installation only (Spot Dock instructions for use)
     - Manufacturer rating
   * - Hazardous areas
     - ATEX / IECEx
     - Spot robot
     - Not intrinsically safe; no explosion-protection rating (certified gas-detector payloads exist but are not part of our units) (`Boston Dynamics Spot gas detector sheet <https://bostondynamics.com/wp-content/uploads/2026/06/spot-gas-detector-salesheet.pdf>`__)
     - Not rated
   * - Machinery safety
     - Machinery Directive 2006/42/EC (CE)
     - Our Spot units (built 2020-2021)
     - Boston Dynamics' current EU declarations cover only later serial numbers; no declaration covering our units is published (Spot instructions for use, EU declaration of conformity)
     - None published
   * - Laser safety
     - IEC 60825-1
     - Spot Arm gripper camera
     - Class 1 (Spot Arm safety and operations manual)
     - Manufacturer declaration
   * - Laser safety
     - IEC 60825-1
     - Body stereo cameras (infrared pattern projectors)
     - Class 1 (`Boston Dynamics Spot specifications <https://bostondynamics.com/wp-content/uploads/2020/10/spot-specifications.pdf>`__)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - FCC Part 15 (FCC ID 2ATBY-NMDB-2)
     - Spot Wi-Fi radio module
     - FCC equipment authorization grant (2019) (`FCC ID record <https://fccid.io/2ATBY-NMDB-2>`__)
     - Third-party certified or tested
   * - Electrical, EMC and radio
     - UL 1564 / CSA C22.2 No. 107.2 (cTUVus)
     - Spot Dock charger
     - Certified (`Boston Dynamics Spot specifications <https://bostondynamics.com/wp-content/uploads/2020/10/spot-specifications.pdf>`__)
     - Third-party certified or tested
   * - Battery transport
     - UN 38.3
     - Spot battery (part 04-00336010-001, 564 Wh lithium-ion)
     - Passed tests T.1 to T.5 and T.7 (independent test laboratory, 2021); ships as UN3480 Class 9 dangerous goods (`UN 38.3 test summary <https://support.bostondynamics.com/sfc/servlet.shepherd/version/download/068US00000fcqb3>`__)
     - Third-party certified or tested

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Remote teleoperation for indoor/outdoor inspection
2. Grasping and picking up objects using the gripper
3. Turning/twisting/pulling tasks such as operating valves
4. Opening doors in manual operation or Autowalk missions
5. Recording and replaying missions (Autowalk) with data capture actions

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

- Access is restricted to trained and authorised personnel. Complete the required safety sign-off before operation and maintain a minimum 3 m clearance around the robot during all operations.

**Approved operating area**

- KINESIS CTP Lab and its designated KINESIS controlled operating areas.

Operations outside the approved area require a submitted and approved
`Robotics Review Committee (RRC) Mission Review Form <https://docs.google.com/forms/d/e/1FAIpQLSdj0OyfnCpAIcmQqXW_oNY_B6kJzBgunmGXpXxznvEGFAQ2Ew/viewform>`_ before the experiment begins.

Keywords
--------

``mobile robot`` · ``quadruped`` · ``ground robot`` · ``robotic arm`` · ``manipulation`` · ``inspection`` · ``indoor`` · ``outdoor`` · ``Spot`` · ``legged``


.. include:: /_includes/contact-lab-manager.inc
