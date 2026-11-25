# RI-RS G0W0 and evGW0 band gaps of monolayer h-BN and O2Sn2 with CP2K

Inputs and outputs of periodic RI-RS G0W0 and evGW0 calculations (CP2K, `PROPERTIES%BANDSTRUCTURE%GW`)
for the h-BN and O2Sn2 monolayers with five aug-MOLOPT-GTH orbital basis sets, each with the recommended
numerical settings.

## Band gaps

Indirect band gaps in eV, without spin-orbit coupling (SOC). Core hours = wall time of the G0W0 run x 32 cores
(8 MPI ranks x 4 OpenMP threads, Noctua 2).

| basis | h-BN G0W0 | h-BN evGW0 | O2Sn2 G0W0 | O2Sn2 evGW0 | G0W0 core hours h-BN | G0W0 core hours O2Sn2 |
|---|---|---|---|---|---|---|
| aug-SZV-MOLOPT-GTH-tier-2 | 7.51 | 8.08 | 5.01 | 5.38 | 0.13 | 0.37 |
| aug-DZVP-MOLOPT-GTH-tier-1 | 6.82 | 7.18 | 5.11 | 5.49 | 0.30 | 0.67 |
| aug-DZVP-MOLOPT-GTH-tier-2 | 6.85 | 7.24 | 5.11 | 5.51 | 0.65 | 1.5 |
| aug-TZVP-MOLOPT-GTH-tier-1 | 7.07 | 7.49 | 5.01 | 5.41 | 1.9 | 3.6 |
| aug-TZVP-MOLOPT-GTH-tier-2 | 7.14 | 7.58 | 5.04 | 5.46 | 4.2 | 7.4 |

- O2Sn2: converged in the basis to about 0.05 eV.
- h-BN: not converged in the basis. The conduction-band minimum at Γ extends into the vacuum and needs diffuse
  basis functions; the gap rises from aug-DZVP to aug-TZVP.
- SOC changes the h-BN gap by less than 1 meV and lowers the O2Sn2 gap by 9-12 meV (`G0W0+SOC` lines in `run.out`).

## Settings (all runs)

- CP2K master from 24 November 2026 or later (source revision 3ee82f042). CP2K 2026.1 gives wrong GW
  energies with `METHOD GAPW`; these runs use GPW.
- PBE, `GTH_SOC_POTENTIALS`, CUTOFF 500 Ry, REL_CUTOFF 100 Ry
- Monkhorst-Pack k-point mesh and `KPOINTS_W` 12x12x1, `NUM_TIME_FREQ_POINTS 30`
- `&AUTO_RI` with `RI_AO_RATIO 3`
- `&RI_RS` / `&GRID_OPTIMIZATION` with `RS_AO_RATIO 10` (aug-SZV-MOLOPT-GTH-tier-2) or `7` (all other bases)
- evGW0: the same input with an empty `&EVGW0` section in `&GW` (experimental in the RI-RS code)

Convergence of these settings (checked with all five basis sets): RI_AO_RATIO 3 agrees with 5 within 13 meV,
RS_AO_RATIO 7 agrees with 10 within 7 meV (aug-DZVP and aug-TZVP), the 12x12x1 mesh agrees with 20x20x1 within
8 meV.

## Files

```
<material>/<basis>/G0W0/run.inp                       input
<material>/<basis>/G0W0/run.out                       output (gaps: "G0W0 indirect band gap")
<material>/<basis>/G0W0/bandstructure_SCF_and_G0W0    DFT and G0W0 levels on the band-structure path
<material>/<basis>/evGW0/...                          the same for evGW0 ("evGW0 indirect band gap")
BASIS_GTH_MOLOPT_AUG_for_excited_states               orbital basis sets
BASIS_GTH_MOLOPT_AUG_for_excited_states_RI            listed in the inputs; the RI basis comes from &AUTO_RI
GTH_SOC_POTENTIALS                                    pseudopotentials with SOC
```

In `BASIS_GTH_MOLOPT_AUG_for_excited_states` the entry O aug-DZVP-MOLOPT-GTH-tier-2 lacked the line with the
number of sets; the file here has it (value 1).

A level marked `*` in `bandstructure_SCF_and_G0W0` means that the analytic continuation of Σ_c from different
frequency windows spreads by more than 0.05 eV. With aug-TZVP-MOLOPT-GTH-tier-2 no band-edge level is marked.

## Running

```
mpirun -np 8 cp2k.psmp -i run.inp -o run.out     # with OMP_NUM_THREADS=4
```
Run in a folder that contains the basis and potential files.
