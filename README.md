## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |R.Kumaravel | **Reg. No.:** |26010407 |
|---|---|---|---|
| **Date:** |30| **Batch / Section:** | 2026-2030,slot no:260DJ166|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1152" height="1067" alt="image" src="https://github.com/user-attachments/assets/dc8eee11-dd6d-476c-a6f0-2e6e9d5d88ed" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1077" height="1280" alt="image" src="https://github.com/user-attachments/assets/b0ad5925-5aa3-4a81-a619-29f0bd83faa2" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1080" alt="Screenshot 2026-10-24 174924" src="https://github.com/user-attachments/assets/6e14910b-d5d8-44ec-bdae-7cdc74f5c7da" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/519b19aa-f920-40e5-9f86-6d28dd0be88a" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

<img width="1280" height="498" alt="image" src="https://github.com/user-attachments/assets/9cba28d3-1424-4c2c-9d37-f8ecd5c2bf1b" />

<img width="1280" height="448" alt="image" src="https://github.com/user-attachments/assets/47f6b1f4-408b-476b-a43e-63069f31eded" />






### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1063" height="1057" alt="image" src="https://github.com/user-attachments/assets/4ad89203-13be-4cbb-b400-8df217928d07" />
<img width="1280" height="807" alt="image" src="https://github.com/user-attachments/assets/713604a4-1f72-4fb5-9eae-ce74d2b722a5" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1035" height="997" alt="image" src="https://github.com/user-attachments/assets/987d7934-c2b8-4008-8e87-c4b1eddf404c" />
<img width="1050" height="918" alt="image" src="https://github.com/user-attachments/assets/8c993508-b658-4ed8-89bd-e5ceb3fe0590" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
