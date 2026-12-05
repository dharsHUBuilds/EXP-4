# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| **Name: Dharshan.V** | | **Reg. No.: 26018159** | |
|---|---|---|---|
| **Date: 30.11.2026** | | **Batch / Section: 26ODJ084** | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS USING PROTEUS

### Half wave rectifier without filter
<img width="1080" height="606" alt="hw without filter" src="https://github.com/user-attachments/assets/5d5ad8f7-957a-4f4a-8fe4-9b8cc0b9d4b3" />

<img width="638" height="346" alt="EXP 4 HW WITHOUT FILTER  CIRCUIT" src="https://github.com/user-attachments/assets/fe117223-4ca4-45f4-bbb3-07a4c37b4e53" />

### Half wave rectifier with filter
<img width="1249" height="575" alt="hw with filter" src="https://github.com/user-attachments/assets/3064e2af-1e64-4a77-9b7b-df270e984ab8" />

<img width="674" height="615" alt="EXP 4 HW WITH FILTER CIRCUIT" src="https://github.com/user-attachments/assets/50473b71-5470-4617-aea2-a90f47c7e1e1" />

### Full wave bridge rectifier without filter
<img width="1280" height="920" alt="fw without filter" src="https://github.com/user-attachments/assets/f7444382-7e42-4fa6-acd2-fabca8a5fa83" />


<img width="1169" height="583" alt="EXP 4 FW WITHOUT FILTER CIRCUIT" src="https://github.com/user-attachments/assets/9a103b71-4b80-4d59-9e92-68d21589d83d" />

### Full wave bridge rectifier with filter
<img width="1280" height="597" alt="fw with filter4" src="https://github.com/user-attachments/assets/8a874e34-b9a3-4f7d-8988-683b7e67618a" />

<img width="978" height="814" alt="EXP 4 FW WITH FILTER CIRCUIT" src="https://github.com/user-attachments/assets/4cf5b623-1701-4898-9aaf-faa5b75fe7c0" />

## SIMULATED WAVEFORMS USING PROTEUS

### Half wave rectifier without filter – waveform
<img width="644" height="300" alt="EXP 4 HW WITHOUT FILTER GRAPH" src="https://github.com/user-attachments/assets/e202bb48-a990-4019-9e19-468bca55c5d4" />

### Half wave rectifier with filter – waveform
<img width="641" height="292" alt="EXP 4  HW WITH FILTER GRAPH" src="https://github.com/user-attachments/assets/0c1bce7d-1db3-4d3d-9cea-422cce57653b" />

### Model Graph
<img width="1280" height="765" alt="half wave graph" src="https://github.com/user-attachments/assets/61dc041b-b58b-45b1-bbcc-641869e89d0d" />

### Full wave bridge rectifier without filter – waveform
<img width="643" height="308" alt="EXP 4 FW WITHOUT FILTER GRAPH" src="https://github.com/user-attachments/assets/0b647b4f-83c8-4536-8b5d-0954f21c3e1f" />

### Full wave bridge rectifier with filter – waveform
<img width="1093" height="589" alt="EXP 4 FW WITH FILTER GRAPH" src="https://github.com/user-attachments/assets/cccb0e79-95a5-478a-975d-db89763c95bd" />

### Model Graph
<img width="1280" height="833" alt="full wave graph" src="https://github.com/user-attachments/assets/5c6ad7f0-0c81-4ece-ab02-9851a4de4a4c" />


## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.





















































































