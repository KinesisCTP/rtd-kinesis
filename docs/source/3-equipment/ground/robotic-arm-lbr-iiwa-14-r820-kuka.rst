.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: be82881d-4fe7-49a0-a82f-c4a4fc6b74bf

=====================================
Robotic Arm - LBR iiwa 14 R820 - KUKA
=====================================

.. container:: equipment-kicker

   KUKA · LBR iiwa 14 R820

.. figure:: ../../_static/images/106_lbr-iiwa-kuka.png
   :alt: Robotic Arm - LBR iiwa 14 R820 - KUKA
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Robotic Arm - LBR iiwa 14 R820 - KUKA

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - KUKA
   * - **Model**
     - LBR iiwa 14 R820
   * - **Equipment class**
     - Robot manipulation
   * - **Location**
     - C3.B2.029.E (KINESIS CTP)
   * - **Quantity**
     - 1
   * - **Status**
     - Active


Overview
--------

The KUKA LBR iiwa 14 R820 is a 7-axis collaborative robotic arm used for research tasks such as assembly, inspection, and human-robot collaboration. It is operated via the KUKA Sunrise Cabinet controller and smartPAD teach pendant, with Java-based applications developed and managed in KUKA Sunrise.OS / Sunrise.Workbench.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Mobility**
     - Fixed
   * - **Reach**
     - 820 mm
   * - **Degrees of freedom**
     - 7
   * - **Payload**
     - 14 kg
   * - **Pose repeatability**
     - 0.15 mm
   * - **Weight**
     - 29.9 kg
   * - **Controller**
     - KUKA Sunrise Cabinet
   * - **Ingress protection**
     - IP54
   * - **Operating temperature**
     - 5 to 45 °C
   * - **Operating environment**
     - Indoor

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **Joint torque sensors in all seven axes**: collision detection, hand guiding, and compliant control (`manufacturer page <https://www.kuka.com/en-de/products/robot-systems/industrial-robots/lbr-iiwa>`__)

  - Axis-specific torque accuracy ±2% of maximum torque



**Compatible payload equipment**

- :doc:`Robotic Gripper - 3-Finger Adaptive - Robotiq </3-equipment/ground/robotic-gripper-3-finger-adaptive-robotiq>`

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
     - Manipulator, including the in-line wrist
     - IP54 (`KUKA LBR iiwa product page <https://www.kuka.com/en-ch/products/robotics-systems/industrial-robots/lbr-iiwa>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - KUKA Sunrise Cabinet controller
     - IP20; for use indoors inside a protected area (KUKA Sunrise Cabinet assembly instructions)
     - Manufacturer rating
   * - Environment
     - Intended use
     - Manipulator and controller
     - Indoor use only; outdoor and underground operation are excluded by the manufacturer (KUKA LBR iiwa operating instructions)
     - Not rated
   * - Hazardous areas
     - ATEX / IECEx
     - Manipulator and controller
     - Not rated for explosive atmospheres; the manufacturer lists such use as misuse (KUKA LBR iiwa operating instructions)
     - Not rated
   * - Functional safety
     - ISO 13849-1
     - Robot safety functions (emergency stop, safe stops, velocity, workspace, torque and collision monitoring)
     - Performance Level d, Category 3, with safety components proof-tested at least every 12 months (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration
   * - Functional safety
     - IEC 62061
     - Robot safety functions
     - SIL 2 (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration
   * - Machinery safety
     - Machinery Directive 2006/42/EC
     - Manipulator with controller (partly completed machinery)
     - Declaration of incorporation; the integrated cell needs its own conformity assessment and CE marking (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration
   * - Machinery safety
     - ISO 10218-1
     - Industrial robot
     - Applied standard (equivalent to ANSI/RIA R15.06-2012 Part 1); collaborative applications must be validated by the integrator (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - IEC 60204-1
     - Robot electrical equipment
     - Applied standard (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - IEC 61000-6-2 / IEC 61000-6-4 (EMC and Low Voltage Directives, CE)
     - KUKA Sunrise Cabinet controller
     - Immunity and emissions for industrial environments; CE marked (KUKA LBR iiwa operating instructions)
     - Manufacturer declaration

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Jogging and teaching motions using the smartPAD
2. Running Java-based robot applications via Sunrise.Workbench and the smartPAD
3. Assembly, inspection, research, and human-robot collaboration tasks

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- KUKA Sunrise.OS
- KUKA Sunrise.Workbench
- WorkVisual 4.0


Safety & operating limits
-------------------------

**Access and operational conditions**

- Only trained and authorised personnel may programme or run the robot.

**Approved operating area**

- The installed KUKA workcell inside the KINESIS CTP Lab.

Operations outside the approved area require a submitted and approved
`Robotics Review Committee (RRC) Mission Review Form <https://docs.google.com/forms/d/e/1FAIpQLSdj0OyfnCpAIcmQqXW_oNY_B6kJzBgunmGXpXxznvEGFAQ2Ew/viewform>`_ before the experiment begins.

Keywords
--------

``robotic arm`` · ``collaborative robot`` · ``cobot`` · ``manipulation`` · ``KUKA`` · ``iiwa`` · ``7-axis`` · ``indoor`` · ``human-safe``


.. include:: /_includes/contact-lab-manager.inc
