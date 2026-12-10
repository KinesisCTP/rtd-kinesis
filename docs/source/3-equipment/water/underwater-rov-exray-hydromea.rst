.. GENERATED FROM THE KINESIS VAULT — DO NOT EDIT THIS PAGE DIRECTLY.
.. equipment_id: d2818ca9-767c-4fe1-8a8f-d72321642fc1

=================================
Underwater ROV - EXRAY - Hydromea
=================================

.. container:: equipment-kicker

   Hydromea · EXRAY

.. figure:: ../../_static/images/529_rov-exray-hydromea.png
   :alt: Underwater ROV - EXRAY - Hydromea
   :class: equipment-page-image
   :figclass: equipment-page-figure
   :align: center

   Underwater ROV - EXRAY - Hydromea

.. list-table:: At a glance
   :class: equipment-facts-table
   :widths: 32 68
   :header-rows: 0

   * - **Manufacturer**
     - Hydromea
   * - **Model**
     - EXRAY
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

The Hydromea EXRAY is a compact two-ROV system optimised for confined and enclosed underwater spaces, including ship ballast tanks, pontoons, storage tanks, flooded cavities, and complex internal structures. Its two ROV bodies are identical and interchangeable. In paired operation, whichever body is connected to the 100 m topside tether and carries the powered Docking Station acts as the primary relay; the other carries the passive Docking Rail and operates as the tetherless FLYOUT over LUMA. Either body can assume either role. The wireless FLYOUT configuration is not intended for open-water operation.

Specifications
--------------

.. list-table::
   :class: equipment-spec-table
   :widths: 38 62
   :header-rows: 0

   * - **Mobility**
     - Underwater
   * - **Dimensions**
     - 580 x 380 x 130 (L x W x H) mm
   * - **Weight**
     - 9 kg
   * - **Degrees of freedom**
     - 6
   * - **Maximum speed**
     - 1 m/s
   * - **Typical endurance**
     - 240 min
   * - **Maximum endurance**
     - 360 min
   * - **Battery energy capacity**
     - 201.6 Wh
   * - **Maximum depth**
     - 100 m
   * - **Tether length**
     - 100 m
   * - **Light output**
     - 4,800 lm
   * - **Camera tilt range**
     - +/-70 degrees
   * - **Camera horizontal field of view**
     - 110 °
   * - **Operating temperature**
     - 0 to 40 °C
   * - **Deployment environment**
     - Confined spaces
   * - **Operating environment**
     - Indoor and outdoor
   * - **Sensing modalities**
     - RGB
   * - **Resolution**
     - FHD video; FHD and 4K still images
   * - **Frame rate**
     - 24 fps
   * - **Output formats**
     - .mkv, .jpeg, .raw
   * - **System composition**
     - Two identical and interchangeable EXRAY ROV bodies
   * - **Role assignment**
     - Dynamic by tether connection and installed Docking Station or Docking Rail

Payloads & onboard sensors
--------------------------

**Installed as standard**

- **Camera and lighting on each ROV body** (`manufacturer page <https://files.hydromea.com/exray/EXRAY_Technical_Specifications.pdf>`__)

  - FHD video at 24 fps; FHD, 4K or RAW stills
  - 110° horizontal field of view; ±70° tilt; 2.5 to 3x optical zoom
  - Adjustable LED lighting up to 4,800 lm



**Optional and interchangeable payloads**

- **Docking Station payload**: powered and cabled; makes the tethered body the primary relay

- **Docking Rail payload**: passive; lets the second body operate as the tetherless FLYOUT over the LUMA optical link


Typical workflows
-----------------

1. Operating either ROV body as the tethered primary relay for confined-space inspection
2. Operating either ROV body as the tetherless FLYOUT via the LUMA optical link
3. Object interaction using optional payloads (gripper, vacuum cleaner)

.. note::

   These examples are an overview. Follow the current equipment manual and SOP,
   where available, together with the applicable risk assessment and training,
   for the complete procedure.

Software & dependencies
-----------------------

- NAVIA


Safety & operating limits
-------------------------

.. warning::

   - Key hazards include rotating thrusters, tether trips or entanglement, LiPo thermal runaway, collision after loss of control, and drowning at the water's edge.
   - Keep at least 1 m clear of armed thrusters and disarm the ROV before lifting or transport.
   - Assign dedicated tether management throughout tethered operation.
   - Inspect connectors and O-rings before deployment and follow the power-on-last sequence.

**Access and operational conditions**

- Requires hands-on training and authorisation. Minimum two-person rule during all operations. PFDs must be worn during field deployments.

**Environmental limits**

- Operate only in the water conditions and depth limits stated in the equipment manual.
- Operate at 0–40 °C and no deeper than 100 m.
- Restrict deployment to currents no greater than 2 knots and visibility suitable for the approved mission.
- The tetherless FLYOUT configuration is not approved for open-water operation.

**Required attire and conditional PPE**

- Long pants.
- Closed-toed shoes.
- A personal flotation device is required when working at the edge of a tank, quay, vessel, or open water.

**Operational controls**

- Two-person operation
- Plan, route, and supervise the tether or cable throughout operation.



Keywords
--------

``ROV`` · ``underwater`` · ``subsea`` · ``inspection`` · ``tethered`` · ``EXRAY`` · ``robot`` · ``confined space`` · ``ballast tank`` · ``enclosed space`` · ``tank inspection`` · ``compact``


.. include:: /_includes/contact-lab-manager.inc
