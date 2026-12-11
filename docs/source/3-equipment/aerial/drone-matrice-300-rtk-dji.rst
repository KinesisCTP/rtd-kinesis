.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: 0bf75c2e-8349-41bc-af3c-dd3e1bbfcf6c

=============================
Drone - Matrice 300 RTK - DJI
=============================

.. container:: equipment-kicker

   DJI · Matrice 300 RTK

.. figure:: ../../_static/images/329_drone-matrice-300-dji.png
   :alt: Drone - Matrice 300 RTK - DJI
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Drone - Matrice 300 RTK - DJI

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - DJI
   * - **Model**
     - Matrice 300 RTK
   * - **Equipment class**
     - UAV
   * - **Location**
     - C3.B2.029.E (KINESIS CTP)
   * - **Quantity**
     - 1
   * - **Status**
     - Active


Overview
--------

The DJI Matrice 300 RTK is an industrial quadcopter drone platform designed for professional aerial operations such as mapping, inspection, surveillance, and data collection. It supports RTK positioning for higher-accuracy navigation, multiple payload configurations (including multi-gimbal setups), and real-time video downlink for mission monitoring.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Mobility**
     - Aerial
   * - **Unfolded dimensions**
     - 810 x 670 x 430 (L x W x H) mm
   * - **Folded dimensions**
     - 430 x 420 x 430 (L x W x H) mm
   * - **Weight without batteries**
     - 3.6 kg
   * - **Weight**
     - 6.3 kg
   * - **Payload**
     - 2.7 kg
   * - **Maximum takeoff weight**
     - 9 kg
   * - **Maximum speed**
     - 23 m/s
   * - **Maximum wind resistance**
     - 12 m/s
   * - **Maximum flight time**
     - 55 min
   * - **Service ceiling**
     - 5,000 m
   * - **Additional specifications**
     - The 6.3 kg operating weight includes two TB60 batteries. A 7000 m service ceiling requires high-altitude propellers and takeoff mass no greater than 7 kg.
   * - **Ingress protection**
     - IP45
   * - **Operating temperature**
     - -20 to 50 °C
   * - **Operating environment**
     - Indoor and outdoor
   * - **Sensing modalities**
     - RGB, GPS

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **FPV camera**: forward camera for pilot situational awareness (`manufacturer page <https://enterprise.dji.com/matrice-300/specs>`__)

  - 960p, 145° field of view, 30 fps

- **Obstacle sensing**: binocular vision and infrared time-of-flight sensors on all six sides (`manufacturer page <https://enterprise.dji.com/matrice-300/specs>`__)

  - Vision: 0.7 to 40 m forward, backward, left and right; 0.6 to 30 m up and down (needs more than 15 lux)
  - Infrared time-of-flight: 0.1 to 8 m, 30° field of view

- **Built-in RTK positioning**: dual-antenna RTK module with multi-constellation GNSS

  - Hover accuracy ±0.1 m vertical and horizontal with RTK

- **Payload interface**: DJI gimbal ports and an Onboard SDK (OSDK) port

  - Single downward gimbal as standard; dual downward and upward gimbals with the connectors below
  - OSDK port: 24 V, 4 A
  - 2.7 kg maximum payload; 55 min maximum flight time without payload



**Optional and interchangeable payloads**

- **DJI Zenmuse H20T**: quad-sensor gimbal camera for inspection and mapping (`manufacturer page <https://enterprise.dji.com/zenmuse-h20-series/specs>`__)

  - Zoom camera: 20 MP 1/1.7-inch CMOS, 23x hybrid optical zoom, up to 200x
  - Wide camera: 12 MP 1/2.3-inch CMOS, 82.9° diagonal field of view
  - Radiometric thermal camera: 640 x 512 uncooled VOx, -40 to 150 °C (high gain) or -40 to 550 °C (low gain)
  - Laser rangefinder: 3 to 1200 m, ±(0.2 m + 0.15% of distance)
  - 828 g

- **DJI CSM Radar**: top-mounted circular-scanning millimetre-wave radar that adds all-round obstacle detection, including thin obstacles such as wires and branches, in darkness, dust, or fog (`manufacturer page <https://dl.djicdn.com/downloads/matrice-300/20210203%20/CSM_Radar_Product_Information.pdf>`__)

  - Detection range 1.5 to 30 m (about 15 m on strongly reflective and 10 m on weakly reflective objects)
  - 360° horizontal; ±15° vertical

- **DJI OSDK Expansion Module**: top-mounted adapter that exposes the Onboard SDK port so a companion computer or custom sensor can be powered, read flight telemetry, and command the aircraft (`manufacturer page <https://dl.djicdn.com/downloads/matrice-300/20210702/OSDK_Expansion_Module_Product_Information20210702.pdf>`__)

  - OSDK port plus two I/O ports (time sync, UART at 3.3 V)
  - Power from the aircraft OSDK port: 24 V, 4 A (96 W)
  - USB connection to an onboard computer such as DJI Manifold 2

- **DJI dual-gimbal and upward-gimbal connectors**: enable two downward payloads and one upward payload at the same time

- **DJI D-RTK 2 High-Precision GNSS Mobile Station**: ground base station for centimetre-level RTK positioning (`manufacturer page <https://www.dji.com/d-rtk-2/info>`__)

  - GPS, BeiDou, GLONASS and Galileo (multi-frequency)
  - RTK accuracy 1 cm + 1 ppm horizontal, 2 cm + 1 ppm vertical (RMS)
  - IP65


**Compatible payload equipment**

- :doc:`Hyperspectral Camera - microHSI 410 SHARK - Corning </3-equipment/sensors/hyperspectral-camera>`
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
     - M300 RTK aircraft with TB60 batteries
     - IP45 (under laboratory conditions; may reduce over time) (`DJI M300 RTK user manual <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_User_Manual_EN_v4.0.pdf>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - Aircraft with upward or dual gimbal connector
     - IP44, only with a waterproof payload (`DJI M300 RTK user manual <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_User_Manual_EN_v4.0.pdf>`__)
     - Manufacturer rating
   * - Environment
     - Operating limits
     - M300 RTK aircraft
     - -20 to 50 °C; wind up to 12 m/s; service ceiling 5,000 m (7,000 m with high-altitude propellers) (`DJI M300 RTK user manual <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_User_Manual_EN_v4.0.pdf>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - Zenmuse H20T payload
     - IP44; -20 to 50 °C (`DJI H20 series specifications <https://enterprise.dji.com/zenmuse-h20-series/specs>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - CSM Radar
     - IP45; -20 to 50 °C (`DJI M300 RTK user manual <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_User_Manual_EN_v4.0.pdf>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - D-RTK 2 base station
     - IP65; -20 to 55 °C (`DJI D-RTK 2 user guide <https://dl.djicdn.com/downloads/d-rtk-2/20230621/D-RTK_2_Mobile_Station_User_Guide_v2.6_multi_.pdf>`__)
     - Manufacturer rating
   * - Hazardous areas
     - ATEX / IECEx
     - Aircraft, payloads and base station
     - No explosion-protection rating published; not for use in classified hazardous zones (DJI M300 RTK user manual and safety guidelines)
     - None published
   * - Laser safety
     - IEC 60825-1:2014
     - Zenmuse H20T laser rangefinder (905 nm)
     - Class 1M (can be hazardous when viewed through optical instruments) (`DJI H20 series specifications <https://enterprise.dji.com/zenmuse-h20-series/specs>`__)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - EU Radio Equipment Directive 2014/53/EU
     - M300 RTK aircraft and D-RTK 2
     - EU declaration of conformity (`DJI M300 RTK safety guidelines <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_Disclaimer_and_Safety_Guidelines_v1.4.pdf>`__)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - FCC Part 15 / ISED
     - M300 RTK aircraft
     - Compliant with FCC Part 15 and ISED licence-exempt rules (`DJI M300 RTK safety guidelines <https://dl.djicdn.com/downloads/matrice-300/20230518UM/M300_RTK_Disclaimer_and_Safety_Guidelines_v1.4.pdf>`__)
     - Manufacturer declaration
   * - Aviation
     - US Remote ID (14 CFR Part 89, ASTM F3411)
     - M300 RTK aircraft, firmware v05.01.01.00 or later
     - Standard Remote ID built in (`DJI Enterprise Remote ID notice <https://enterprise-insights.dji.com/blog/remote-id-dji-enterprise-drones>`__)
     - Manufacturer declaration
   * - Aviation
     - EU class identification (Regulation 2019/945)
     - M300 RTK aircraft
     - No EU class mark (C0 to C6) exists for this model (`EASA list of class-marked drones <https://www.easa.europa.eu/en/domains/drones-air-mobility/drones-evtol-designs/drones-eu-operations>`__)
     - None published
   * - Battery transport
     - UN 38.3
     - TB60 flight batteries (274 Wh each)
     - No UN 38.3 test summary published by DJI; batteries above 160 Wh fall under dangerous-goods shipping rules (`DJI TB60 battery safety guidelines <https://dl.djicdn.com/downloads/matrice-300/20230728/M300_RTK_Intelligent_Flight_Battery_Safety_Guidelines_V1.4_Multi.pdf>`__)
     - None published

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Pre-flight checklist including propeller integrity, GPS lock, battery level, and firmware status
2. Configure payloads (single/dual downward gimbals and/or upward gimbal) for imaging or inspection tasks
3. RTK-enabled flight for higher-accuracy positioning and mission execution
4. Mission flight with real-time video downlink for mapping, inspection, or surveillance
5. Post-flight data export and firmware updates using DJI Pilot 2 or DJI Assistant 2 (Enterprise Series)

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- DJI Pilot 2
- DJI Assistant 2 (Enterprise Series)


Safety & operating limits
-------------------------

**Access and operational conditions**

- Only trained and authorised personnel may operate the drone. All operations must maintain visual line of sight (VLOS). Outdoor flights require a GCAA-issued drone pilot licence and prior EHS approval — no outdoor flight may proceed without EHS permit and no-fly zone verification.

**Approved operating area**

- KINESIS CTP Arena and flight locations explicitly approved through the applicable NYUAD EHS and aviation-authority processes.

Keywords
--------

``drone`` · ``UAV`` · ``aerial mapping`` · ``RTK`` · ``survey`` · ``photogrammetry`` · ``outdoor`` · ``professional`` · ``inspection`` · ``indoor``


.. include:: /_includes/contact-lab-manager.inc
