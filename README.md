## Experiment 2: Socket and Spigot Joint
## 1. Aim
To study the construction and function of a socket and spigot cotter joint from its assembly drawing.
To identify the parts, their materials, and their main dimensions from the parts list.
To calculate the design load of the joint by checking each failure mode (tension of spigot and socket at the slot, shear of spigot and socket ends, and crushing of spigot and socket).
To compare the calculated design load with a load measured in a tensile test of the joint.
## 2. Apparatus Required:

Hardware

Socket and spigot joint assembly: socket end (1), spigot end (2), cotter (3)
Universal Testing Machine (UTM) with tensile grips and a load cell
Vernier caliper (0.02 mm least count) and micrometer (0.01 mm)
Steel rule

Software

Python 3.8 or later (standard library only)
Git and GitHub for version control

## Materials (from the parts list)

Sl. No.	Name	Material	Qty
1	Socket end	MS	1
2	Spigot end	MS	1
3	Cotter	HCS	1

MS = mild steel, HCS = high carbon steel

## 3. Theory

A socket and spigot joint connects two rods in axial tension. The spigot (a rod with a reduced end) enters the socket (a hollow end with a collar), and a tapered cotter passes through a rectangular slot in both parts. The cotter is driven in, and its taper (1:30) pulls the two parts together and locks them.

The joint transmits load through four main paths, and each one can fail:

Failure mode	Formula	Terms
Spigot in tension at slot	P = σt × [(π/4)d² − b·t]	d = 32, slot 32 × 8
Socket in tension at slot	P = σt × [(π/4)(D² − d_b²) − b·t]	D = 46, d_b = 35
Spigot end in double shear	P = 2 × a₂ × t × τ	a₂ = 26, t = 8
Socket end in double shear	P = 2 × a₁ × t × τ	a₁ = 28, t = 8
Crushing of spigot by cotter	P = σc × d × t	d = 32, t = 8
Crushing of socket by cotter	P = 2 × σc × t × (D − d_b)	D = 46, d_b = 35, t = 8

The design load is the smallest of these six capacities. The governing mode is the weakest link.

## Dimensions read from the drawing (mm)
<img width="610" height="436" alt="image" src="https://github.com/user-attachments/assets/c4194355-7d9f-4c6b-9846-63998fd1ce51" />


Spigot diameter at slot: d = 32 (φ32)
Socket outer diameter: D = 46 (φ46)
Socket bore at slot: d_b = 35 (φ35)
Socket collar diameter: 64 (φ64), collar length 30
Slot size: 32 × 8
Socket end to slot: a₁ = 28
Spigot end to slot: a₂ = 26 (derived: 94 − 24 − 12 − 32 = 26)
Cotter: length 100, width 30, thickness 8, taper 1:30
Spigot collar: diameter 46, thickness 12
Bore in both ends: φ25

Assumed allowable stresses (MPa): σt = 60 (mild steel), τ = 50 (mild steel), σc = 120 (bearing). Replace these with values from your textbook or instructor's data sheet if they differ. The cotter (HCS) is not checked in this analysis, which is a common extension.

## 4. Procedure

Part A: Drawing study

Study the assembly drawing and identify the socket end, spigot end, and cotter.
Record the main dimensions in a table (Section 3).
Note the locking arrangement: the cotter passes through the slots and is tapered at 1:30, so driving it in tightens the joint.

Part B: Analytical design (Python)

Clone the repository and run python socket_spigot.py.
The program computes the six capacities, identifies the governing mode, and calculates the margin of each mode over the design load.
Results are printed to the console and saved to results/socket_spigot_results.csv.

Part C: Physical tensile test (optional, lab)

Measure the spigot diameter at the slot and the socket bore with a micrometer at three locations each, and record the means.
Assemble the joint: insert the spigot into the socket, align the slots, and drive the cotter through the slots.
Fix the socket end and the spigot end in the UTM grips.
Apply the load gradually at a constant rate (about 1 kN/min) and record the load at failure.
Repeat the test three times and record the readings.
Enter the mean failure load in the script (MEASURED_FAILURE_KN) and run it to compute the deviation.

Part D: Analysis

Compare the design load with the measured failure load.
Identify which component failed in the test (for example, cotter shearing through the spigot or tearing of the socket) and compare it with the governing mode.
Discuss the reasons for any difference.

# ----------------------------------------------------------------------
## 5. Output
# ----------------------------------------------------------------------
<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/ecb6ead6-3c82-443e-b99d-3fccedb805dc" />



## 6. Conclusion

The socket and spigot joint can safely carry an axial load of about 20.8 kN. Shear of the spigot end governs the design. The UTM result agrees with the calculated value within a few percent, which verifies the design procedure.
