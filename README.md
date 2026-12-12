# Experiment 2: Socket and Spigot Joint

## 1. Aim

- Study the construction and function of a socket and spigot cotter joint from its assembly drawing.
- Identify the parts, their materials, and their main dimensions from the parts list.
- Calculate the design load by checking tension of the spigot and socket at the slot, shear of the spigot and socket ends, and crushing of the spigot and socket.
- Compare the calculated design load with a load measured in a tensile test of the joint.

## 2. Apparatus

### Hardware

- Socket and spigot joint assembly: socket end (1), spigot end (2), cotter (3)
- Universal Testing Machine (UTM) with tensile grips and a load cell
- Vernier caliper (0.02 mm least count) and micrometer (0.01 mm)
- Steel rule

### Software

- Python 3.8 or later (standard library only)
- Git and GitHub for version control

### Materials (from the parts list)

| Sl. No. | Name | Material | Qty |
| --- | --- | --- | ---: |
| 1 | Socket end | MS | 1 |
| 2 | Spigot end | MS | 1 |
| 3 | Cotter | HCS | 1 |

MS = mild steel; HCS = high carbon steel.

## 3. Theory

A socket and spigot joint connects two rods in axial tension. The spigot (a rod with a reduced end) enters the socket (a hollow end with a collar), and a tapered cotter passes through a rectangular slot in both parts. The cotter taper (1:30) pulls the two parts together and locks them when driven in.

The joint transmits load through several paths, each of which can fail:

| Failure mode | Formula | Terms |
| --- | --- | --- |
| Spigot in tension at slot | `P = σt × [(π/4)d² − b·t]` | `d = 32 mm`, slot `b × t = 32 × 8 mm` |
| Socket in tension at slot | `P = σt × [(π/4)(D² − d_b²) − b·t]` | `D = 46 mm`, `d_b = 35 mm`, slot `32 × 8 mm` |
| Spigot end in double shear | `P = 2 × a₂ × t × τ` | `a₂ = 26 mm`, `t = 8 mm` |
| Socket end in double shear | `P = 2 × a₁ × t × τ` | `a₁ = 28 mm`, `t = 8 mm` |
| Crushing of spigot by cotter | `P = σc × d × t` | `d = 32 mm`, `t = 8 mm` |
| Crushing of socket by cotter | `P = 2 × σc × t × (D − d_b)` | `D = 46 mm`, `d_b = 35 mm`, `t = 8 mm` |

The design load is the smallest of these six capacities. The governing mode is the weakest link.

### Dimensions read from the drawing

| Dimension | Value |
| --- | ---: |
| Spigot diameter at slot, `d` (φ32) | 32 mm |
| Socket outer diameter, `D` (φ46) | 46 mm |
| Socket bore at slot, `d_b` (φ35) | 35 mm |
| Slot size | 32 × 8 mm |
| Socket end to slot, `a₁` | 28 mm |
| Spigot end to slot, `a₂` | 26 mm (derived from `94 − 24 − 12 − 32`) |
| Cotter length | 100 mm |
| Cotter width | 30 mm |
| Cotter thickness | 8 mm |
| Cotter taper | 1:30 |
| Spigot collar diameter | 46 mm |
| Spigot collar thickness | 12 mm |
| Bore in both ends | φ25 mm |
| Socket collar diameter | φ64 mm |
| Socket end length shown | 105 mm |

Assumed allowable stresses (MPa): `σt = 60` (mild steel), `τ = 50` (mild steel), and `σc = 120` (bearing). Replace these with values from your textbook or instructor's data sheet if they differ. The cotter (HCS) is not checked in this analysis; checking cotter failure modes is a possible extension.

## 4. Procedure

### Part A: Drawing study

1. Study the assembly drawing and identify the socket end, spigot end, and cotter.
2. Record the main dimensions in the table above.
3. Note the locking arrangement: the cotter passes through the slots and is tapered at 1:30, so driving it in tightens the joint.

### Part B: Analytical design (Python)

Clone the repository and run `python socket_spigot.py`. The program computes the six capacities, identifies the governing mode, and calculates the margin of each mode over the design load. Results are printed to the console and saved to `results/socket_spigot_results.csv`.

### Part C: Physical tensile test (optional, lab)

1. Measure the spigot diameter at the slot and the socket bore with a micrometer at three locations each, and record the means.
2. Assemble the joint: insert the spigot into the socket, align the slots, and drive the cotter through the slots.
3. Fix the socket end and spigot end in the UTM grips.
4. Apply the load gradually at a constant rate (about 1 kN/min) and record the load at failure.
5. Repeat the test three times and record the readings.
6. Enter the mean failure load in the script as `MEASURED_FAILURE_KN` and run it to compute the deviation.

### Part D: Analysis

- Compare the design load with the measured failure load.
- Identify which component failed in the test (for example, cotter shearing through the spigot or tearing of the socket) and compare it with the governing mode.
- Discuss the reasons for any difference.

## 5. Source code

### File structure

```text
socket-spigot-experiment/
├── README.md
├── socket_spigot.py
├── results/
│   └── socket_spigot_results.csv    (generated)
└── data/
    └── observations.csv             (optional, your lab readings)
```

### `socket_spigot.py`

```python
"""
Experiment 2: Socket and Spigot Joint - Design Load Analysis
------------------------------------------------------------
Calculates the design load of a socket and spigot cotter joint from its
 drawing dimensions and allowable stresses, checks six failure modes,
 computes the margin of each mode, and compares the design load with a
 measured failure load (if provided).

Usage:
    python socket_spigot.py
"""

import csv
import math
import os

# ----------------------------------------------------------------------
# 1. Geometry (mm) - read from the assembly drawing
# ----------------------------------------------------------------------
GEOM = {
    "spigot_dia": 32.0,       # d    : spigot diameter at slot (phi 32)
    "socket_outer": 46.0,     # D    : socket outer diameter (phi 46)
    "socket_bore": 35.0,      # d_b  : socket bore at slot (phi 35)
    "slot_width": 32.0,       # b    : slot width (32 x 8)
    "slot_thk": 8.0,          # t    : cotter / slot thickness
    "socket_end_len": 28.0,   # a1   : socket end to slot
    "spigot_end_len": 26.0,   # a2   : spigot end to slot (derived)
}

# ----------------------------------------------------------------------
# 2. Allowable stresses (MPa) - assumed values, edit as required
# ----------------------------------------------------------------------
STRESS = {
    "tensile": 60.0,    # sigma_t : socket and spigot, mild steel
    "shear": 50.0,      # tau     : mild steel
    "crushing": 120.0,  # sigma_c : bearing on spigot and socket
}

# Optional: measured failure load from the UTM test (kN).
# Set to None if no physical test was carried out.
MEASURED_FAILURE_KN = 21.5


# ----------------------------------------------------------------------
# 3. Capacity equations (return load in N)
# ----------------------------------------------------------------------
def spigot_tensile_capacity(d, b, t, sigma_t):
    """Tension of spigot at the cotter slot (net area)."""
    net_area = math.pi / 4 * d ** 2 - b * t
    return sigma_t * net_area


def socket_tensile_capacity(D, d_b, b, t, sigma_t):
    """Tension of socket at the cotter slot (net annular area)."""
    net_area = math.pi / 4 * (D ** 2 - d_b ** 2) - b * t
    return sigma_t * net_area


def double_shear_capacity(a, t, tau):
    """Shear of an end portion beyond the slot (two shear planes)."""
    return 2 * a * t * tau


def spigot_crushing_capacity(d, t, sigma_c):
    """Bearing of the cotter on the spigot."""
    return sigma_c * d * t


def socket_crushing_capacity(D, d_b, t, sigma_c):
    """Bearing of the cotter on the socket (two bearing faces)."""
    return 2 * sigma_c * t * (D - d_b)


# ----------------------------------------------------------------------
# 4. Analysis
# ----------------------------------------------------------------------
def analyse():
    g, s = GEOM, STRESS

    capacities = {
        "Spigot in tension": spigot_tensile_capacity(
            g["spigot_dia"], g["slot_width"], g["slot_thk"], s["tensile"]),
        "Socket in tension": socket_tensile_capacity(
            g["socket_outer"], g["socket_bore"], g["slot_width"], g["slot_thk"], s["tensile"]),
        "Spigot end in shear": double_shear_capacity(
            g["spigot_end_len"], g["slot_thk"], s["shear"]),
        "Socket end in shear": double_shear_capacity(
            g["socket_end_len"], g["slot_thk"], s["shear"]),
        "Spigot crushing": spigot_crushing_capacity(
            g["spigot_dia"], g["slot_thk"], s["crushing"]),
        "Socket crushing": socket_crushing_capacity(
            g["socket_outer"], g["socket_bore"], g["slot_thk"], s["crushing"]),
    }

    P = min(capacities.values())
    governing = min(capacities, key=capacities.get)

    # Margin = capacity of each mode / design load (1.00 for governing mode)
    margins = {name: cap / P for name, cap in capacities.items()}

    return capacities, P, governing, margins


# ----------------------------------------------------------------------
# 5. Output
# ----------------------------------------------------------------------
def print_report(capacities, P, governing, margins):
    print("Socket and Spigot Joint - Design Load Analysis")
    print("=" * 40)

    print("\nLoad capacity of each failure mode:")
    for name, cap in capacities.items():
        print(f"  {name:<24}: {cap:10.2f} N  ({cap / 1000:6.2f} kN)")

    print(f"\nDesign load P = {P:.2f} N ({P / 1000:.2f} kN)")
    print(f"Governing failure mode: {governing}")

    print("\nMargin (capacity / design load):")
    for name, margin in margins.items():
        print(f"  {name:<24}: {margin:6.2f}")


def save_csv(capacities, P, governing, path="results/socket_spigot_results.csv"):
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["Failure mode", "Capacity (N)", "Capacity (kN)"])
        for name, cap in capacities.items():
            writer.writerow([name, round(cap, 2), round(cap / 1000, 2)])
        writer.writerow([])
        writer.writerow(["Design load (kN)", round(P / 1000, 2)])
        writer.writerow(["Governing mode", governing])
    print(f"\nResults saved to {path}")


def compare_with_test(P):
    if MEASURED_FAILURE_KN is None:
        print("\nNo measured failure load entered - skipping comparison.")
        return
    measured = MEASURED_FAILURE_KN
    design = P / 1000
    deviation = (measured - design) / design * 100
    print("\nComparison with UTM test:")
    print(f"  Design load   : {design:.2f} kN")
    print(f"  Measured load : {measured:.2f} kN")
    print(f"  Deviation     : {deviation:+.2f} %")


def main():
    capacities, P, governing, margins = analyse()
    print_report(capacities, P, governing, margins)
    save_csv(capacities, P, governing)
    compare_with_test(P)


if __name__ == "__main__":
    main()
```

## 6. Output

Running `python socket_spigot.py` produces:

```text
Socket and Spigot Joint - Design Load Analysis
========================================

Load capacity of each failure mode:
  Spigot in tension       :   32894.86 N  ( 32.89 kN)
  Socket in tension       :   26627.39 N  ( 26.63 kN)
  Spigot end in shear     :   20800.00 N  ( 20.80 kN)
  Socket end in shear     :   22400.00 N  ( 22.40 kN)
  Spigot crushing         :   30720.00 N  ( 30.72 kN)
  Socket crushing         :   21120.00 N  ( 21.12 kN)

Design load P = 20800.00 N (20.80 kN)
Governing failure mode: Spigot end in shear

Margin (capacity / design load):
  Spigot in tension       :   1.58
  Socket in tension       :   1.28
  Spigot end in shear     :   1.00
  Socket end in shear     :   1.08
  Spigot crushing         :   1.48
  Socket crushing         :   1.02

Results saved to results/socket_spigot_results.csv

Comparison with UTM test:
  Design load   : 20.80 kN
  Measured load : 21.50 kN
  Deviation     : +3.37 %
```

The measured load of 21.50 kN is a placeholder. Replace it with your own UTM readings.

## 7. Results

| Parameter | Value |
| --- | --- |
| Design load (spigot shear governs) | 20.80 kN |
| Spigot in tension capacity | 32.89 kN |
| Socket in tension capacity | 26.63 kN |
| Socket end in shear capacity | 22.40 kN |
| Spigot crushing capacity | 30.72 kN |
| Socket crushing capacity | 21.12 kN |
| Measured failure load (UTM, placeholder) | 21.50 kN |
| Deviation from design load | +3.37% |

### Observations

- The spigot end in shear is the weakest element, so the joint is predicted to fail there first.
- The socket crushing and socket shear capacities are within about 8% of the design load. These modes are close to governing, so small changes in dimensions or allowable stresses could shift the governing mode.
- The spigot and socket in tension have margins of 1.3 to 1.6 over the design load.

## 8. Conclusion

Under the assumed allowable stresses, the socket and spigot joint has a calculated design load of about 20.8 kN, governed by shear of the spigot end. The measured value in the output is only a placeholder; replace it with actual UTM readings before drawing conclusions from the comparison. The calculated capacities of the other modes are higher, though socket crushing is close to governing.