# About this repository
Here there is the result of the QED calculations of the next to leading order corrections for the process:

 gamma gamma -> mu^+ mu^- gamma

The result of calculating the corrections is the realization of the analytical expressions in the form of functions in the language C.

**1. All variables are dimensionless and must be dimensioned by the mass of the muon.**

**2. For final result the number returned by the functions must be multiplied by (4 pi alpha)^4/m_{mu}^2.**

# Main functions
The main order for the differential scattering cross-section is realized in the form of the following function

`double born(double *vars);` in the file **born.c**

the array `double *vars` has five numbers:

`vars[0] = s; vars[1] = s1; vars[2] = s2; vars[3] = t1; vars[4] = t2;`

where `s,s1,s2,t1,t2` are lorentz invariants. 

***

The next to leading order QED corrections have two functions:
1. Corrections with one fermion line (muon line)

`double nlo1(double *vars);` in the file **nlo1.c**

here the array `double *vars` has eight numbers:

`vars[0] = s; vars[1] = s1; vars[2] = s2; vars[3] = t1; 
vars[4] = t2; vars[5] = np1; vars[6] = np2; vars[7] = Eph;`

where `np1` and `np2` are scalar products of momentum of muons `p1` and `p2` with four vector `n` of reference frame, in which define the maximum energy `Eph` of soft photon.



2. Corrections with two fermion lines (with light by light box diagrams)

`double nlo2(double *vars);` in the file **nlo2.c**

here the array `double *vars` has six numbers:

`vars[0] = s; vars[1] = s1; vars[2] = s2; vars[3] = t1; 
vars[4] = t2; vars[5] = m;`

where `m` is a fermion mass in the light by light diagrams.

***

# Auxiliary functions

Functions for basis master integrals and other functions are defined in **nlo_functions.c**