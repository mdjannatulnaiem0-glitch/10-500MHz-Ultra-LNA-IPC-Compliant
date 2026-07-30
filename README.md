# 10-500MHz-Ultra-LNA-IPC-Compliant
An ultra-low noise RF Broadband Amplifier (LNA) designed for 10-500 MHz SDR applications to boost weak antenna signals (down to -120 dBm), fully compliant with IPC industrial standards.
nasa Crete a roman space 

# 10-500 MHz Ultra-Low Noise RF Amplifier (LNA) for SDR

An industry-grade, IPC-compliant Broadband Low Noise Amplifier (LNA) designed to receive and amplify extremely weak RF signals (down to -120 dBm) from an antenna within the 10 MHz to 500 MHz frequency spectrum, preparing the signal for Software Defined Radio (SDR) processing.

---

## 🚀 Key Specifications
* **Frequency Range:** 10 MHz to 500 MHz (VHF/UHF Bands)
* **Minimum Input Signal:** -120 dBm
* **Target Gain:** +15 dB to +20 dB (Flat across the bandwidth)
* **Noise Figure (NF):** < 1.5 dB (Optimized for weak signal reception)
* **Impedance:** 50 $\Omega$ Input/Output Controlled Impedance
* **Application:** SDR Front-End, Ham Radio, Satellite Ground Station, RF Pre-amplifier

---

## 📋 IPC Compliance & PCB Design Standards

To ensure signal integrity at high frequencies and meet international manufacturing guidelines, this PCB is designed in strict accordance with IPC standards:

### 1. Classification & Substrate (IPC-2221B & IPC-4101)
* **IPC Class:** **Class 2** (Dedicated Service Electronic Products).
* **Substrate Material:** **FR-4 High-Tg** / Rogers (Optional for sub-1dB Noise Figure), optimized for stable dielectric constant ($\epsilon_r \approx 4.4$) across 500 MHz.
* **Layer Count:** 2-Layer Board with a continuous, unbroken Bottom Ground Plane for EMI/RFI shielding.
* **Copper Weight:** 1 oz (35 µm) outer layers.

### 2. Impedance Matching & Trace Geometry (IPC-2141A)
* **Controlled Impedance:** RF input and output traces are designed as **Microstrip lines** calculated exactly for **50 $\Omega$ characteristic impedance** using IPC-2141A formulas.
* **Trace Clearance:** Clearance rules follow **IPC-2221B (Table 6-1)** to avoid cross-talk and maintain signal isolating boundaries. 
* **Via Stitching:** Ground via-stitching is implemented along the RF paths to minimize parasitic inductance and prevent resonance, adhering to high-frequency layout practices.

### 3. Footprints & Solder Control (IPC-7351B & IPC-SM-840)
* **Component Footprints:** All SMD components (0603/0805 packages and SOT-89/SOT-343 RF transistors/ICs) comply with **IPC-7351B (Density Level B: Nominal Land Patterns)** for optimal solder joint reliability.
* **Solder Mask:** **IPC-SM-840 Class T** compliant. Solder mask expansion is kept at 2 mils (0.05 mm) to prevent solder bridging on tight RF IC pads while avoiding copper exposure on transmission lines.

---

## 🛠️ Hardware Architecture

### RF Front-End Topology
1. **Antenna Input:** 50 $\Omega$ SMA Connector.
2. **ESD Protection & High-Pass Filter:** To block low-frequency AM/FM broadcast interference and protect the active stage from static discharge.
3. **Active Stage (LNA):** Utilizing a high-linearity, ultra-low-noise MMIC (e.g., PSA4-5043+, SPF5043Z, or a discrete GaAs FET transistor) biased for high IP3 and low noise.
4. **Output Stage:** 50 $\Omega$ SMA output matched directly to the SDR RF input port.

---

## 📦 Manufacturing & Assembly Deliverables

The repository contains all required industrial-grade fabrication files under the `/Manufacturing` folder:
* **Gerber Data:** RS-274X format with complete copper, solder mask, and silkscreen layers.
* **NC Drill Files:** Excellon format defining plated RF ground vias.
* **Bill of Materials (BOM):** Standardized CSV containing Manufacturer Part Numbers (MPN) and IPC footprint codes.
* **Centroid File:** Pick & Place X-Y coordinate data for automated SMT line assembly.

---

## 📜 Quality Assurance
Visual and physical assembly attributes align with **IPC-A-610G Class 2** (Acceptability of Electronic Assemblies). No solder-mask on RF ground pads, and thermal reliefs are optimized for high-frequency grounding stability.

# [: Arduino Nano Custom Baseboard]

## Overview
This is an industry-standard PCB project designed strictly following IPC guidelines. ]

## Key Features & IPC Standards Followed
* **Design Standard:** Designed according to **IPC-2221** (Generic Standard on Printed Board Design).
* **Footprints:** Custom and library footprints validated against **IPC-7351B** for perfect land patterns.
* **Manufacturing Level:** Optimized for **IPC-A-610 Class 2** (Dedicated Service Electronic Products).
* **Trace Parameters:** Trace width calculated using IPC-2221 calculator for 1A current carrying capacity.

## Board Specifications
* **Layers:** 2-Layer / 4-Layer
* **Material:** FR-4 (IPC-4101 compliant)
* **Minimum Trace Width:** 12 mil
* **Minimum Clearance:** 10 mil
* **Via Size:** 0.3mm (Hole) / 0.6mm (Ring)

## Repository Structure
* `/Schematic` - PDF and Source Schematic files.
* `/Layout` - PCB design source files.
* `/Manufacturing` - Gerber files, Bill of Materials (BOM), and Pick & Place files.
* 

# [: Arduino Nano Custom Baseboard]

## Overview
This is an industry-standard PCB project designed strictly following IPC guidelines. ]

## Key Features & IPC Standards Followed
* **Design Standard:** Designed according to **IPC-2221** (Generic Standard on Printed Board Design).
* **Footprints:** Custom and library footprints validated against **IPC-7351B** for perfect land patterns.
* **Manufacturing Level:** Optimized for **IPC-A-610 Class 2** (Dedicated Service Electronic Products).
* **Trace Parameters:** Trace width calculated using IPC-2221 calculator for 1A current carrying capacity.

## Board Specifications
* **Layers:** 2-Layer / 4-Layer
* **Material:** FR-4 (IPC-4101 compliant)
* **Minimum Trace Width:** 12 mil
* **Minimum Clearance:** 10 mil
* **Via Size:** 0.3mm (Hole) / 0.6mm (Ring)

## Repository Structure
* `/Schematic` - PDF and Source Schematic files.
* `/Layout` - PCB design source files.
* `/Manufacturing` - Gerber files, Bill of Materials (BOM), and Pick & Place files.

## 🛠️ PCB Design & Manufacturing Specifications (IPC Standards)

This project has been designed strictly following international IPC guidelines to ensure high reliability and manufacturability (DFM).

| Parameter | Specification | Compliance Standard |
| :--- | :--- | :--- |
| **Base Material** | FR-4 (High Tg preferred for RF) | IPC-4101 |
| **Layer Stackup** | 2-Layer / 4-Layer | IPC-2221A |
| **Copper Thickness** | 1 oz (35 µm) Outer Layers | IPC-2152 |
| **Min Trace Width/Spacing** | 8 mils / 8 mils | IPC-2221 |
| **RF Impedance Control** | 50 Ω ± 10% (Coplanar Waveguide) | IPC-2152 |
| **Target Temp Rise ($\Delta T$)**| 10°C at max load | IPC-2221 |
| **SMD Footprints** | Land Pattern Class B (Nominal) | IPC-7351B |
| **Surface Finish** | ENIG (Gold) - Recommended for RF | IPC-A-610 |
