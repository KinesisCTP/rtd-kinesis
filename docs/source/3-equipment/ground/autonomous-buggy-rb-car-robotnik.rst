.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: 863085cf-39f1-490e-90f5-e2a55823835e

====================================
Autonomous Buggy - RB-CAR - Robotnik
====================================

.. container:: equipment-kicker

   Robotnik · RB-CAR

.. figure:: ../../_static/images/451_buggy-rbcar-robotnik.jpg
   :alt: Autonomous Buggy - RB-CAR - Robotnik
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Autonomous Buggy - RB-CAR - Robotnik

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - Robotnik
   * - **Model**
     - RB-CAR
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

The Robotnik RB-CAR is a 4x4 electric research buggy (based on a Polaris RANGER EV chassis) with servo-actuated steering and traction controlled by an onboard computer for manual driving, teleoperation, or autonomous operation. It is used for autonomous navigation R&D, perception testing, and data collection on approved outdoor campus test roads.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Mobility**
     - Wheeled
   * - **Dimensions**
     - 2727 x 1444 x 2082 (L x W x H) mm
   * - **Weight**
     - 800 kg
   * - **Passenger capacity**
     - 2
   * - **Payload**
     - 227 kg
   * - **Manufacturer maximum speed**
     - 9.72 m/s
   * - **Operational speed limit**
     - 5.56 m/s
   * - **Maximum range**
     - 70 km
   * - **Maximum slope**
     - 30 %
   * - **Towing capacity**
     - 680 kg
   * - **Battery charge capacity**
     - 240 Ah
   * - **Battery voltage**
     - 48 V
   * - **Operating temperature**
     - 0 to 40 °C
   * - **Operating environment**
     - Outdoor

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **SICK LMS511-10100 PRO 2D LiDAR**: front-mounted outdoor scanner with heating; used for obstacle detection, not as a certified safety function (`manufacturer page <https://www.sick.com/ag/en/catalog/products/lidar-and-radar-sensors/lidar-sensors/lms5xx/lms511-10100-pro/p/p215941>`__)

  - 190° field of view; scan frequency 25 to 100 Hz
  - Short-range (PRO SR) variant, up to 80 m; about 40 m at 10% remission
  - Ethernet; IP67; 24 V DC; -30 to +50 °C operating temperature

- **u-blox ZED-F9P GNSS receiver (C099-F9P board)**: multi-band, RTK-capable positioning; puck antenna with ground plate mounted on the roof bar (`manufacturer page <https://www.u-blox.com/en/product/zed-f9p-module>`__)

  - GPS, GLONASS, Galileo and BeiDou concurrently
  - RTK accuracy 0.01 m + 1 ppm (CEP); update rate up to 20 Hz

- **Inertial measurement unit (IMU)**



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
     - Operating temperature
     - RB-CAR vehicle
     - 0 to 40 °C (`Robotnik RB-CAR datasheet <https://robotnik.eu/wp-content/uploads/2023/01/Robotnik-RB-CAR-Datasheet-221226-EN.pdf>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529 (IP code)
     - RB-CAR vehicle
     - No ingress rating published; the manufacturer warns against water and oil contact (Robotnik RB-CAR user manual)
     - None published
   * - Environment
     - IEC 60529
     - SICK LMS511 front LiDAR
     - IP65 and IP67; -30 to +50 °C (`SICK datasheet <https://www.sick.com/media/pdf/1/41/941/dataSheet_LMS511-10100-PRO_1046135_en.pdf>`__)
     - Manufacturer rating
   * - Hazardous areas
     - ATEX / IECEx
     - RB-CAR vehicle
     - Not for use where flammable or corrosive gas is present (Robotnik RB-CAR user manual)
     - Not rated
   * - Functional safety
     - ISO 13849-1 / IEC 62061
     - Vehicle emergency-stop and laser-stop functions
     - No Performance Level or SIL published; the e-stop disables traction and steering and engages the brake, but does not replace the seated driver (Robotnik RB-CAR user manual)
     - None published
   * - Functional safety
     - IEC 61508 / ISO 13849-1
     - SICK Flexi Soft safety controller (controller hardware only)
     - SIL 3, PL e, Category 4 (EC type-examination) (`SICK datasheet <https://www.sick.com/media/pdf/7/77/477/dataSheet_FX3-CPU000000_1043783_en.pdf>`__)
     - Third-party certified or tested
   * - Functional safety
     - Machine-safety legislation
     - SICK LMS511 front LiDAR
     - Not a safety component; obstacle detection only (`SICK datasheet <https://www.sick.com/media/pdf/1/41/941/dataSheet_LMS511-10100-PRO_1046135_en.pdf>`__)
     - Not rated
   * - Machinery safety
     - Machinery Directive / ISO 3691-4 / road homologation
     - RB-CAR vehicle
     - Research prototype built on a commercial all-terrain electric vehicle; no vehicle-level conformity or road approval is published, and the manufacturer requires an operator in the driver's seat (Robotnik RB-CAR user manual)
     - None published
   * - Laser safety
     - IEC 60825-1:2014
     - SICK LMS511 front LiDAR (905 nm)
     - Class 1 (eye-safe) (`SICK datasheet <https://www.sick.com/media/pdf/1/41/941/dataSheet_LMS511-10100-PRO_1046135_en.pdf>`__)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - IEC 61000-6-2 / IEC 61000-6-3 (CE, cTUVus)
     - SICK LMS511 front LiDAR
     - EMC for industrial environments; EU declaration of conformity and cTUVus listing (`SICK datasheet <https://www.sick.com/media/pdf/1/41/941/dataSheet_LMS511-10100-PRO_1046135_en.pdf>`__)
     - Manufacturer declaration

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Pre-drive checks and safety system reset (local/remote E-stop and handbrake interlock)
2. Manual driving with steering wheel and pedals
3. Teleoperation using gamepad (with remote E-stop as safety device)
4. Autonomous navigation research and perception testing in controlled areas
5. Data collection using onboard sensors (e.g., lidar, GPS) via ROS
6. Battery charging in a ventilated area after use

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- ROS
- Ubuntu 20.04

Development repositories
------------------------

- `KinesisCTP/rb-car <https://github.com/KinesisCTP/rb-car>`_ — Kinesis CTP onboarding workspace for Robotnik RB-CAR development with ROS 1 Noetic.


Safety & operating limits
-------------------------

**Approved operating area**

- Service Road behind campus (Amber Zone).
- Ring Road (Amber Zone).

Operations outside the approved area require a submitted and approved
`Robotics Review Committee (RRC) Mission Review Form <https://docs.google.com/forms/d/e/1FAIpQLSdj0OyfnCpAIcmQqXW_oNY_B6kJzBgunmGXpXxznvEGFAQ2Ew/viewform>`_ before the experiment begins.

Keywords
--------

``autonomous vehicle`` · ``ground robot`` · ``self-driving`` · ``car`` · ``outdoor`` · ``ROS`` · ``wheeled`` · ``research platform``


.. include:: /_includes/contact-lab-manager.inc
