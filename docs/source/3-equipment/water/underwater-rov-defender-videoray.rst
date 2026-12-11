.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: 4ada61e0-9c75-488f-9aed-bebf2d9ca4c2

====================================
Underwater ROV - Defender - VideoRay
====================================

.. container:: equipment-kicker

   VideoRay · Defender

.. figure:: ../../_static/images/517_defender-rov.png
   :alt: Underwater ROV - Defender - VideoRay
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Underwater ROV - Defender - VideoRay

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - VideoRay
   * - **Model**
     - Defender
   * - **Equipment class**
     - Underwater Robot
   * - **Location**
     - C3.B2.029.E (KINESIS CTP)
   * - **Quantity**
     - 1
   * - **Status**
     - Active


Overview
--------

The VideoRay Mission Specialist Defender is a professional-grade tethered ROV designed for open-water inspection and intervention missions — suitable for harbours, docks, rivers, reservoirs, and offshore environments. Rated to 400 m depth with a 300 m tether and 26.7 kgf thrust (6-DOF). Carries cameras, sonar, and optional accessories (DVL, USBL, manipulator). Preferred platform for any mission in exposed or open bodies of water.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Mobility**
     - Underwater
   * - **Dimensions**
     - 711 x 394 x 238 (L x W x H) mm
   * - **Dry weight**
     - 17.2 kg
   * - **Degrees of freedom**
     - 6
   * - **Maximum forward speed**
     - 1.95 m/s
   * - **Maximum vertical speed**
     - 0.8 m/s
   * - **Maximum lateral speed**
     - 0.46 m/s
   * - **Lifting capacity**
     - 9.5 kg
   * - **Thrust**
     - 26.7 kgf
   * - **Maximum depth**
     - 400 m
   * - **Tether length**
     - 300 m
   * - **Operating environment**
     - Indoor and outdoor
   * - **Sensing modalities**
     - RGB, Sonar
   * - **Resolution**
     - Video up to 1920 x 1080; 13 MP still images
   * - **Frame rate**
     - 25 fps
   * - **Output formats**
     - H.264

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **Forward HD camera**: tilting main camera (`manufacturer page <https://download.videoray.com/documentation/mss/html_defender/specs_camera_hd.html>`__)

  - 1920 x 1080 video at 25 fps; 13 MP stills
  - 16x zoom; autofocus; 85° internal tilt; 80° horizontal field of view

- **Dual LED lights** (`manufacturer page <https://videoray.com/wp-content/uploads/2025_SpecSheet_Defender-2.0.1.pdf>`__)

  - Two independent LED arrays, up to 7,600 lm each
  - 60° spot or 110° flood; 3000 K

- **Navigation package: Nortek DVL (Doppler velocity log), ROV GPS and autopilot**: station keeping, dynamic positioning, and automatic heading, depth and altitude control (`manufacturer page <https://www.nortekgroup.com/products/dvl-1000-300m>`__)

  - DVL: 1 MHz, 300 m depth rating, bottom tracking from 0.1 to 75 m altitude (Nortek DVL1000-300m specifications)
  - Single-ping precision 0.8 cm/s at 1.5 m/s; up to 8 Hz

- **Submersible four-port Ethernet hub**: expansion for additional subsea sensors


- :doc:`Forward-Looking Sonar - Oculus M1200d - Blueprint Subsea </3-equipment/sensors/forward-looking-sonar-oculus-m1200d-blueprint-subsea>` (installed component with its own page)

**Optional and interchangeable payloads**

- **Two Reach Robotics Alpha 5 manipulators**: five-function arms in right- and left-side configuration, each with an RM-5201 master arm controller

  - 400 mm reach; 2 kg lift; 300 m depth rating

- **Downward-facing camera: Atlantas Marine Storm IP**: secondary camera with its own light, mountable under the vehicle (`manufacturer page <https://www.atlantasmarine.com/product/storm-ip/>`__)

  - 2560 x 1440, 1080p or 720p at 25/30 fps (H.264 over IP)
  - 77° diagonal field of view in water; 0.2 lux

- **Green laser scaler**: two parallel lasers at a fixed spacing that project two dots into the camera view as a scale reference for measuring objects and defects (`manufacturer page <https://kb.videoray.com/wp-content/uploads/2023/02/WI-72920-LASER_SCALAR.pdf>`__)

  - 3 in (about 76 mm) between the beams
  - Powered from the vehicle's 12 V supply

- **Mission Specialist EOD accessory skid**: mounts tools and additional equipment under the vehicle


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
     - Depth rating
     - Defender ROV
     - 300 m standard (1,000 m option); our configuration is limited to 300 m by the sonar, DVL, Alpha 5 arms and 300 m tether (`VideoRay Defender datasheet <https://videoray.com/wp-content/uploads/2025_SpecSheet_Defender-2.0.1.pdf>`__)
     - Manufacturer rating
   * - Environment
     - Depth and temperature rating
     - Oculus M1200d sonar
     - 300 m; -5 to +35 °C operating (`Blueprint Subsea Oculus M-Series datasheet <https://download.videoray.com/documentation/mss/pdf/blueprint_subsea/oculus/Oculus_M-Series_Datasheet_EN.pdf>`__)
     - Manufacturer rating
   * - Environment
     - Depth and temperature rating; IEC 60068-2-64 vibration
     - Nortek DVL (DVL1000, 300 m version)
     - 300 m; -4 to +40 °C operating (`Nortek DVL1000-300m datasheet <https://www.nortekgroup.com/products/dvl-1000-300m>`__)
     - Manufacturer rating
   * - Environment
     - Depth and temperature rating
     - Reach Robotics Alpha 5 arms (optional)
     - 300 m sea water; 5 to 35 °C operating (`Reach Robotics Alpha 5 techsheet <https://reachrobotics.com/assets/techsheets/Techsheet-RA-5XXX-Alpha-5-MV007-1.pdf>`__)
     - Manufacturer rating
   * - Environment
     - IEC 60529
     - Workhorse Splashproof Controller (topside)
     - IP65; for all-weather use on deck, not for immersion (VideoRay Defender user manual)
     - Manufacturer rating
   * - Hazardous areas
     - ATEX / IECEx
     - ROV, topside controller and tether system
     - No explosion-protection rating published; not for use in classified hazardous zones (VideoRay Defender manual and datasheet)
     - None published
   * - Laser safety
     - IEC 60825-1
     - Green laser scaler (optional)
     - Laser class not published; the manufacturer warns that the beams can damage eyes (`VideoRay laser scaler instructions <https://kb.videoray.com/wp-content/uploads/2023/02/WI-72920-LASER_SCALAR.pdf>`__)
     - None published
   * - Electrical, EMC and radio
     - High-voltage tether protection
     - 400 V DC tether power system
     - Ground-fault circuit interrupter and line insulation monitor on the 400 V conductors; tethers rated 600 V DC (`VideoRay system voltage advisory <https://download.videoray.com/documentation/mss/html_pro_5/system_voltage.html>`__)
     - Manufacturer declaration
   * - Electrical, EMC and radio
     - CE / FCC
     - Defender system
     - No declaration of conformity published by VideoRay (VideoRay Defender manual and datasheet)
     - None published
   * - Electrical, EMC and radio
     - IEC 61000-6-2 / IEC 61000-6-3
     - Nortek DVL
     - EMC immunity and emissions (`Nortek DVL1000-300m datasheet <https://www.nortekgroup.com/products/dvl-1000-300m>`__)
     - Manufacturer declaration

.. note::

   Ratings, certifications and declarations come from the manufacturers' published documents and apply to the equipment as supplied. Custom payloads, mounts or other modifications made at KINESIS may fall outside them. They do not replace a site-specific risk assessment or permit. Contact the KINESIS team before planning a deployment at an industrial site.

Typical workflows
-----------------

1. Topside setup (console, power supplies, tether) and pre-dive checks
2. Launch and recovery in water tanks or open water
3. Piloting with live video (and sonar when fitted) for inspection tasks
4. Underwater intervention using optional accessories such as a manipulator
5. Post-dive rinsing/soaking with fresh water and drying before storage

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- Greensea IQ control software
- Ubuntu


Safety & operating limits
-------------------------

**Access and operational conditions**

- Trained personnel required with role separation: Pilot, Tether Handler, Accessory Operator/Observer. Two-person rule during launch and recovery. PFDs must be worn when working over open water. The official user manual must be consulted before use.

Keywords
--------

``ROV`` · ``underwater`` · ``subsea`` · ``inspection`` · ``tethered`` · ``Defender`` · ``open water`` · ``deep water`` · ``harbour`` · ``offshore`` · ``river`` · ``robot``


.. include:: /_includes/contact-lab-manager.inc
