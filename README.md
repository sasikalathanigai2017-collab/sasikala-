# ECA05 – Engineering Electromagnetics Lab (MATLAB)
Saveetha School of Engineering – Dept. of ECE · Experiments 1–19

## Folder structure
- `matlab/` – one script per experiment (test values fixed, runs without typing inputs; saves figures to `results/`)
- `results/` – `expNN_output.txt` (command-window output) and `expNN_*.png` (plots)
- `gen_results.py` – regenerates `results/` (Python/NumPy/Matplotlib version of the same formulas)

## How to run
Open MATLAB, set the current folder to `matlab/`, and run any script, e.g. `exp01_coordinate_conversion`.

> **Note:** the outputs in `results/` were produced by a Python replica of the MATLAB scripts and agree with the expected outputs in the lab manual. Re-run the `.m` files in MATLAB to capture your own figure/screen shots for the record.

## Experiment 1: Coordinate System Conversion
```
Test Case (i): Cartesian (x,y,z)=(10,15,20)
Cylindrical coordinates [rho phi z] =
   18.0278   56.3099   20.0000
Spherical coordinates [r theta phi] =
   26.9258   42.0311   56.3099

Test Case (ii): Cylindrical (rho,phi,z)=(10,15,20)
Cartesian coordinates [x y z] =
   9.6593   2.5882   20.0000
Spherical coordinates [r theta phi] =
   22.3607   26.5651   15.0000

Test Case (iii): Spherical (r,phi,theta)=(10,15,20)
Cartesian coordinates [x y z] =
   3.3037   0.8852   9.3969
Cylindrical coordinates [rho phi z] =
   3.4202   15.0000   9.3969
```
![exp01_case1.png](results/exp01_case1.png)
![exp01_case2.png](results/exp01_case2.png)
![exp01_case3.png](results/exp01_case3.png)

## Experiment 2: E and D of a Charged Sphere
```
Electric field intensity E (V/m) =
   4.4939e+15
Electric flux density D (C/m^2) =
   3.9789e+04
```
![exp02_plot.png](results/exp02_plot.png)

## Experiment 3: Force: Point Charges & Parallel Conductors
```
Test Case (i): Point charges
Magnitude of electrostatic force (N) =
    5.3926

Test Case (ii): Parallel conductors
Magnetic force per unit length (N/m) =
   1.0000e-04
```
![exp03_coulomb.png](results/exp03_coulomb.png)
![exp03_parallel.png](results/exp03_parallel.png)

## Experiment 4: Charge Densities
```
line:
Linear charge density (C/m) =
   5.0000e-06

disk:
Surface charge density (C/m^2) =
   1.2732e-05

sphere:
Volume charge density (C/m^3) =
   5.9683e-07
```
![exp04_disk.png](results/exp04_disk.png)
![exp04_line.png](results/exp04_line.png)
![exp04_sphere.png](results/exp04_sphere.png)

## Experiment 5: Potential Difference
```
Potential at Point 1 (V) =
   4.3597e+07
Potential at Point 2 (V) =
   2.4480e+06
Potential difference V1 - V2 (V) =
   4.1149e+07
```
![exp05_potential.png](results/exp05_potential.png)

## Experiment 6: Parallel Plate Capacitor
```
Case 1: Air
Capacitance varies from 0.8854 pF to 1.3281 pF

Case 2: Glass
Capacitance varies from 3.5416 pF to 6.1978 pF

Case 3: Teflon
Capacitance varies from 1.7708 pF to 2.2135 pF

Case 4: Multiple dielectric layers
Capacitance of multilayer dielectric capacitor = 3.8415e-12 F
```
![exp06_case1_air.png](results/exp06_case1_air.png)
![exp06_case2_glass.png](results/exp06_case2_glass.png)
![exp06_case3_teflon.png](results/exp06_case3_teflon.png)
![exp06_case4_multilayer.png](results/exp06_case4_multilayer.png)

## Experiment 7: Spherical Capacitance
```
Case 1: Isolated sphere
Capacitance for R = 0.05 m, er = 1 : 5.563 pF

Case 2: Concentric spheres
Capacitance for R1 = 0.05 m, R2 = 0.15 m, er = 1 : 8.345 pF

Case 3: Two dielectric regions
Minimum capacitance = 27.816 pF (er1 = er2 = 1)
Maximum capacitance = 139.078 pF (er1 = er2 = 5)
```
![exp07_concentric.png](results/exp07_concentric.png)
![exp07_isolated.png](results/exp07_isolated.png)
![exp07_two_dielectrics.png](results/exp07_two_dielectrics.png)

## Experiment 8: Coaxial Cable Capacitance
```
Case 1: Inner radius
C' for a = 1 mm, b = 10 mm, er = 2.5 : 60.40 pF/m

Case 2: Outer radius
C' for a = 1 mm, b = 10 mm, er = 3 : 72.48 pF/m

Case 3: Relative permittivity
C' for a = 1 mm, b = 10 mm, er = 2.5 : 60.40 pF/m
```
![exp08_inner.png](results/exp08_inner.png)
![exp08_outer.png](results/exp08_outer.png)
![exp08_permittivity.png](results/exp08_permittivity.png)

## Experiment 9: Dielectric–Free Space Boundary (E)
```
Case 1: Relative permittivity from angles
Relative permittivity of medium 2 = 2.1470

Case 2: Comparison of electric fields
Relative permittivity values =
   2.0000   2.5000   2.0000
```
![exp09_angles.png](results/exp09_angles.png)
![exp09_fields.png](results/exp09_fields.png)
![exp09_ratio.png](results/exp09_ratio.png)

## Experiment 10: Magnetic Boundary Conditions
```
Case 1: mur1=1, mur2=1
Magnetic field intensity in medium 1 = 10 A/m
Magnetic field intensity in medium 2 = 10 A/m
Magnetic flux density in medium 1 = 1.2566e-05 T
Magnetic flux density in medium 2 = 1.2566e-05 T

Case 2: mur1=4, mur2=1
Magnetic field intensity in medium 1 = 10 A/m
Magnetic field intensity in medium 2 = 40 A/m
Magnetic flux density in medium 1 = 5.0265e-05 T
Magnetic flux density in medium 2 = 5.0265e-05 T

Case 3: mur1=0.3, mur2=2
Magnetic field intensity in medium 1 = 10 A/m
Magnetic field intensity in medium 2 = 1.5 A/m
Magnetic flux density in medium 1 = 3.7699e-06 T
Magnetic flux density in medium 2 = 3.7699e-06 T
```
![exp10_case1.png](results/exp10_case1.png)
![exp10_case2.png](results/exp10_case2.png)
![exp10_case3.png](results/exp10_case3.png)

## Experiment 11: Flux Density in Ferromagnetic Materials
```
Case 1: Effect of length
B = 0.0628 T

Case 2: Effect of width
Width (m)    B (T)
0.02         0.6283
0.04         0.6283
0.06         0.6283
0.08         0.6283
0.10         0.6283

Case 3: Effect of H
H (A/m)      B (T)
200           0.2513
500           0.6283
1000          1.2566
1500          1.8850
2000          2.5133
```
![exp11_H.png](results/exp11_H.png)
![exp11_length.png](results/exp11_length.png)
![exp11_width.png](results/exp11_width.png)

## Experiment 12: Fields of an Infinite Conductor
```
Case 1: Effect of distance
r(m)   H(A/m)     B(T)        E(V/m)
0.1      15.9155 2.0000e-05    3595.10
1         1.5915 2.0000e-06     359.51
5         0.3183 4.0000e-07      71.90
10        0.1592 2.0000e-07      35.95

Case 2: Effect of current at fixed distance
Current (A)   H (A/m)  E (V/m)
5              0.3979 8987.7
10             0.7958 8987.7
20             1.5915 8987.7
30             2.3873 8987.7
50             3.9789 8987.7

Case 3: Illustrative voltage variation (lambda taken numerically equal to I - demonstration only)
V (V)      E (V/m)    H (A/m)
100        1.798e+11   1.5915
300        5.393e+11   4.7746
500        8.988e+11   7.9577
700        1.258e+12   11.1408
1000       1.798e+12   15.9155
```
![exp12_current.png](results/exp12_current.png)
![exp12_distance.png](results/exp12_distance.png)
![exp12_voltage.png](results/exp12_voltage.png)

## Experiment 13: Intrinsic Impedance & Phase Velocity
```
Case 1: mur = 5, er = 5
Intrinsic impedance = 376.73 Ohms
Phase velocity = 5.996e+07 m/s

Case 2: Vary relative permittivity (mur=1)
er     eta(Ohms)  vp(m/s)
1         376.73   2.998e+08
2         266.39   2.120e+08
4         188.37   1.499e+08
6         153.80   1.224e+08
8         133.20   1.060e+08

Case 3: Vary relative permeability (er=2)
mur    eta(Ohms)  vp(m/s)
1         266.39   2.120e+08
2         376.73   1.499e+08
3         461.40   1.224e+08
4         532.78   1.060e+08
5         595.67   9.480e+07
```
![exp13_case1.png](results/exp13_case1.png)
![exp13_case2.png](results/exp13_case2.png)
![exp13_case3.png](results/exp13_case3.png)

## Experiment 14: Polarization & Susceptibility
```
Case 1: Air, Water, Glass
Material      er       chi_e
Air           1.0       0.0
Water        80.0      79.0
Glass         6.0       5.0

Case 2: Silicon, Teflon, Paper
Material      er     chi_e   P (C/m^2)
Silicon      11.7      10.7     9.4738e-05
Teflon        2.1       1.1     9.7394e-06
Paper         3.0       2.0     1.7708e-05

Case 3: Rubber, Oil, Plastic
Material      er     chi_e   P (C/m^2)
Rubber        3.5       2.5     2.2135e-05
Oil           2.2       1.2     1.0625e-05
Plastic       2.3       1.3     1.1510e-05
```
![exp14_case1.png](results/exp14_case1.png)
![exp14_case2.png](results/exp14_case2.png)
![exp14_case3.png](results/exp14_case3.png)

## Experiment 15: Inductance
```
Case 1: Self and mutual inductance
Self inductance = 25.6327 H
Mutual inductance M12 = 2.1333 H
Mutual inductance M21 = 0.0853 H

Case 2: Solenoid inductance vs length
Length (m)   Inductance (H)
0.05         0.00063
0.10         0.00031
0.15         0.00021
0.20         0.00016
0.25         0.00013
0.30         0.00010
0.35         0.00009
0.40         0.00008
0.45         0.00007
0.50         0.00006

Case 3: Toroid inductance vs area
Area (m^2)   Inductance (H)
0.0001       0.00005
0.0002       0.00010
0.0003       0.00015
0.0004       0.00020
0.0005       0.00025
```
![exp15_case1.png](results/exp15_case1.png)
![exp15_case2.png](results/exp15_case2.png)
![exp15_case3.png](results/exp15_case3.png)

## Experiment 16: ULA Radiation Pattern
```
Case 1: Compare number of elements
lambda = 0.03 m, d = 0.015 m

Case 2: Compare element spacing
lambda = 0.1250 m

Case 3: Beam steering
Progressive phase beta = -2.7207 rad
Main beam found at theta = 30.0 degrees
```
![exp16_case1.png](results/exp16_case1.png)
![exp16_case2.png](results/exp16_case2.png)
![exp16_case3.png](results/exp16_case3.png)

## Experiment 17: Antenna Gain
```
Test Case (1): f = 2.4 GHz, A = 0.01 m^2, efficiency = 0.85
Wavelength            = 0.1250 m
Linear antenna gain   = 6.836
Antenna gain          = 8.35 dBi

Test Case (2): f = 2.4 GHz, A = 0.01 m^2, efficiency = 0.7
Wavelength            = 0.1250 m
Linear antenna gain   = 5.630
Antenna gain          = 7.50 dBi

Test Case (3): f = 3 GHz, A = 0.01 m^2, efficiency = 0.85
Wavelength            = 0.1000 m
Linear antenna gain   = 10.681
Antenna gain          = 10.29 dBi
```
![exp17_cartesian.png](results/exp17_cartesian.png)
![exp17_polar.png](results/exp17_polar.png)

## Experiment 18: Half-Power Beamwidth
```
Test Case: n = 4
Left half-power angle  = -23.51 degrees
Right half-power angle = 23.51 degrees
HPBW                   = 47.02 degrees

Test Case: n = 6
Left half-power angle  = -19.29 degrees
Right half-power angle = 19.29 degrees
HPBW                   = 38.57 degrees

Test Case: n = 8
Left half-power angle  = -16.74 degrees
Right half-power angle = 16.74 degrees
HPBW                   = 33.49 degrees
```
![exp18_cartesian.png](results/exp18_cartesian.png)
![exp18_polar.png](results/exp18_polar.png)

## Experiment 19: Antenna Efficiency
```
Test Case (1): Pin = 100 W, Prad = 80 W
Total efficiency       = 80.00 %
Efficiency in dB       = -0.97 dB
Power lost             = 20.00 W (20.00 %)

Test Case (2): Pin = 100 W, Prad = 90 W
Total efficiency       = 90.00 %
Efficiency in dB       = -0.46 dB
Power lost             = 10.00 W (10.00 %)

Test Case (3): Pin = 120 W, Prad = 102 W
Total efficiency       = 85.00 %
Efficiency in dB       = -0.71 dB
Power lost             = 18.00 W (15.00 %)
```
![exp19_mismatch.png](results/exp19_mismatch.png)
![exp19_rad_eff.png](results/exp19_rad_eff.png)
![exp19_surface.png](results/exp19_surface.png)

