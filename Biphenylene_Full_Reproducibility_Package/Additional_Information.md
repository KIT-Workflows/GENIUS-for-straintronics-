# Additional Information

**GENIUS for straintronics: Agentic AI-assisted mapping of band-gap windows in biphenylene**

This document preserves material removed from the original Supplementary Information. Figures and tables retain their original supplementary identifiers (S numbers); references explicitly marked “Supplementary Information” refer to the reduced supplement. Figure files should be placed in the `figures/` subdirectory alongside this README.

# Scope and provenance

The original supplementary archive contains the full set of nominal 0–20% loading sweeps used in the manuscript. The repository snapshot is commit `9506c3207c1b332fb8adab2bf18742e1a0e05216`. There are 10,450 tracked files and 277 directories with band outputs. Of these 10,450 files, 252 constitute the canonical electronic structure sweeps (6 model/direction combinations, 2 loading signs and 21 magnitudes including zero). The repeated zero reference calculations are counted as archived runs and are not considered to be independent physical systems. The remaining 25 band calculations are in the auxiliary run inventory and are not included in the canonical sweeps.

The primary comparison is based on the nominal 0–14% interval highlighted in the source which plots the notebooks. All the subsequent points through to 20% are given both in the text and in the machine-readable data (including the structurally distorted end points). None of the intervals should be taken as indicating a mechanically or dynamically stable range. All the final electronic calculations do converge, but electronic self-consistency and structural force convergence do not establish dynamical stability. There have been no independent phonon calculations performed on the archived configurations (including those which exhibit the main positive band separations). The gap windows reported therefore represent the electronic response along the constrained deformation branches and do not establish the dynamical stability of the corresponding structures.

# FHI-aims version and species-specific numerical settings

The representative final HSE06 calculations were performed using FHI-aims version `220429` (commit `1a4f1D7ce`). The archived carbon species definitions for the tight and intermediate settings contain the original default-file headers dated 2009 and 2017, respectively, while the hydrogen intermediate definition contains the 2017 header.

The effective species-specific numerical parameters are summarized in the Table S2 (original SI numbering) below. Both carbon settings employ identical radial and angular integration-grid parameters, potential cutoff parameters and Hartree multipole expansion limits. The main difference is the orbital basis: the tight setting includes the complete first and second basis tiers, whereas the intermediate setting includes the complete first tier and a subset of the second tier, reducing the number of orbital basis functions per carbon atom from 39 to 21. Additional functions designated by the `for_aux` keyword contribute exclusively to the auxiliary basis.

The intermediate settings were selected for the one-dimensional structures to reduce the computational cost associated with their larger unit cells. Independent convergence tests between the two numerical settings were not performed.

| Parameter               |   C (tight)   | C (intermediate) | H (intermediate) |
|:------------------------|:-------------:|:----------------:|:----------------:|
| `l_hartree`             |       6       |        6         |        6         |
| `cut_pot`               | 4.0, 2.0, 1.0 |  4.0, 2.0, 1.0   |  4.0, 2.0, 1.0   |
| `basis_dep_cutoff`      |   $10^{-4}$   |    $10^{-4}$     |    $10^{-4}$     |
| `radial_base`           |    34, 7.0    |     34, 7.0      |     24, 7.0      |
| `radial_multiplier`     |       2       |        2         |        2         |
| `outer_grid`            |      434      |       434        |       434        |
| First tier              |   Complete    |     Complete     |     Complete     |
| Second tier             |   Complete    |     Partial      |     Partial      |
| Orbital basis functions |      39       |        21        |        6         |

Table S2. Effective species-specific numerical settings employed in the representative final HSE06 calculations. The number of orbital basis functions excludes functions designated exclusively for the auxiliary basis.

# Executed inputs and geometry lineage

All 84 final sheet geometries agree with their HSE06-`light` relaxation restart. Of the 1D set, 167 of the 168 final geometries agree with the PBE-`light` restart. The nominal $+1\%$ zigzag-ribbon geometry doesn’t quite correspond to a canonical relaxation endpoint. Table S3 (original SI numbering) identifies the four zigzag-ribbon tensile precursors for which force convergence was not verified. The additional stages present in the folders therefore can’t be assumed to have preceded the final band input. The final logs are again identical to the geometries in the corresponding single-point inputs in all 252 cases.

Forty nanotube tension folders contain extra, undeclared band files. Only the segments requested by the executed control echoed in `aims.out` are included. Three zero-label nanotube current control files request 200 points, but their executed logs and actual output both use 150; these are metadata edits, not inconsistent electronic spectra. The zero-label cases are armchair-tube compression and zigzag-tube compression/tension. Full path-level flags are in `canonical_band_runs.csv`.

| Nominal label (%) | Last maximum force (eV Å$^{-1}$) | Final HSE06 electronic run |
|------------------:|---------------------------------:|:---------------------------|
|                 0 |                        0.0132822 | Converged                  |
|                 1 |                        0.0132822 | Converged                  |
|                 3 |                        0.0169997 | Converged                  |
|                 4 |                        0.0341500 | Converged                  |

Table S3. **Zigzag-ribbon tensile precursors with no verified force convergence.** These are the final logged maximum force components (not the residual force values re-computed at the HSE06 single-point geometry). The configured target is 0.005 eV Å$^{-1}$. The nominal +1% case also has no exact matching relaxation endpoint.

# Band-edge convention and numerical precision

For neutral spin-unpolarised systems, we have $N_e = 6n_{\rm C} + N_{\rm H}$, as the calculations explicitly include the carbon core electrons. The band index is $n = N_e/2$: 18 for the sheet, 144 for each nanotube, 145 for the armchair ribbon, and 146 for the zigzag ribbon. At each stored wavevector the eigenvalues are ordered, and the signed separation is $\Delta_{\mathcal K}=\min E_{n+1}-\max E_n$. We do not define the band edges from smeared occupation cutoffs. Five decimal places in the data tables preserve the extraction precision; they are not an indication of physical or numerical accuracy. No interpolation is performed to determine the extrema or critical strains.

All the eigenvalues in the figures are referenced to the Fermi level of the respective calculation. This is a sensible convention for comparing gaps, it doesn’t in any way fix the absolute band alignment between different structures. For the same electron-count-indexed band pair, if you restrict the extremum search to the finite sampling set $\mathcal K$, you will find $\Delta_{\mathcal K} \geq E_g^{\mathrm{BZ}}$, where $E_g^{\mathrm{BZ}}$ is the signed separation as evaluated over the full Brillouin zone (as defined in the main text). This is, of course, a problem for the 2d sheet, as the path we sample doesn’t even cover the interior of the Brillouin zone. Finite sampling can also lead to an overestimate of a 1D gap or to a failure to detect a very narrow crossing. Negative separations obviously indicate overlap between the sampled states. We have not independently assessed the sensitivity of the electronic eigenvalues and band extrema to the different orbital and auxiliary basis sets used in the `tight` and `intermediate` calculations. This is particularly pertinent to the meV-scale positive separations observed in the nanotubes, the robustness of which with respect to basis-set convergence is unverified.

An additional numerical constraint relates to the sensitivity of the electronic spectra to the Gaussian occupation width. Over the nominal $0$–$14$% strain interval, the small positive sampled separations observed for the nanotubes are of the same order as, or less than, the occupation widths used in the self-consistent calculations. The occupation width is not a direct uncertainty bound on the eigenvalues so the robustness of these separations with respect to variation in this parameter has not been independently verified. These are thus taken to be near-crossing electronic states rather than evidence of genuine electronic gaps.

# Extended-deformation geometry diagnostics

| Model and loading          | Nominal magnitude (%) | Diagnostic                                         |
|:---------------------------|----------------------:|:---------------------------------------------------|
| Zigzag ribbon, compression |                    19 | Carbon $z$ span $\approx0.02$ Å; width 31.06 Å     |
| Zigzag ribbon, compression |                    20 | Carbon $z$ span 4.98 Å; width 24.84 Å              |
| Zigzag tube, compression   |                    19 | Cross-section spans $10.33\times10.33$ Å           |
| Zigzag tube, compression   |                    20 | Cross-section spans $8.64\times12.97$ Å            |
| Zigzag tube, tension       |                    17 | Largest third-carbon-neighbor distance 1.7829 Å    |
| Zigzag tube, tension       |          18 / 19 / 20 | Corresponding distances 1.8557 / 1.9337 / 2.0188 Å |

Table S4. **Geometry diagnostics for extended deformations.** Spans refer to carbon atoms and are computed from the archived Cartesian coordinates. The largest third-carbon-neighbor distance is a geometric descriptor, not a bond-order or fracture criterion.

# Descriptive geometry–spectrum comparisons

Table S6 (original SI numbering) gives the within-branch Spearman ranks over the nominal 0–14% window. Here $D=100\,\mathrm{std}(d)/\langle d\rangle$ is the population coefficient of variation of the reference C–C lengths, ECN is the mean over carbon sites and $A$ is the RMS change of all local reference C–C–C angles. Geometry and band separation both have the imposed strain as the control variable. The ranks therefore represent deterministic sweeps; the atoms and strain points are not treated as independent experimental replicates.

The four individual provisional zigzag ribbon tensile inputs are held and flagged in the data. As their nominal zero reference has not achieved force convergence, *all 21 states* in this tensile branch are also flagged as provisional reference and are therefore excluded from the reference-derived rank comparisons. The absolute shape descriptors are still available, but there is no discernible feature in those provisional coordinates which can be assigned to a buckling transition.

| Model           | Loading     | $\rho(D,\Delta_{\mathcal{K}})$ | $\rho(\mathrm{ECN},\Delta_{\mathcal{K}})$ | $\rho(A,\Delta_{\mathcal{K}})$ |
|:----------------|:------------|-------------------------------:|------------------------------------------:|-------------------------------:|
| armchair tube   | Compression |                         -0.989 |                                    +0.989 |                         -0.989 |
| armchair tube   | Tension     |                         +0.157 |                                    -0.157 |                         +0.161 |
| zigzag tube     | Compression |                         +0.346 |                                    -0.346 |                         +0.346 |
| zigzag tube     | Tension     |                         -0.996 |                                    +0.996 |                         -0.989 |
| armchair ribbon | Compression |                         -1.000 |                                    +1.000 |                         -1.000 |
| armchair ribbon | Tension     |                         +0.896 |                                    -0.896 |                         +0.896 |
| zigzag ribbon   | Compression |                         +0.529 |                                    -0.529 |                         +0.529 |
| zigzag ribbon   | Tension     |                              — |                                         — |                              — |
| x sheet         | Compression |                         -1.000 |                                    +1.000 |                         -1.000 |
| x sheet         | Tension     |                         +0.704 |                                    -0.704 |                         +0.704 |
| y sheet         | Compression |                         -0.336 |                                    +0.336 |                         -0.336 |
| y sheet         | Tension     |                         -1.000 |                                    +1.000 |                         -1.000 |

Table S6. **Descriptive correlations between geometry and sampled band separation.** Within-branch Spearman coefficients for bond length diversity ($D$), mean effective coordination number (ECN) and RMS angular change (A) over nominal strains of 0–14%. The coefficients are a measure of co-variation along deterministic strain sweeps and do not imply causality or statistical significance. Zigzag ribbon tension is excluded as its reference geometry has not been established to have force convergence.

# Energy differences along the archived deformation paths

For each of the 252 final HSE06 single-point calculations, we extract the last compact uncorrected total energy and define $$\Delta E_{\rm C}(\varepsilon)=
\frac{E_{\rm uncorr}(\varepsilon)-E_{\rm uncorr}(0;\text{same branch})}{N_{\rm C}}.$$ Each loading sign has its own zero reference. The numerator is the total cell energy (including H for the ribbons) and the denominator is the carbon count. The composition and the executed SCF input settings are all the same within each branch. The geometries follow the audited routes above: HSE06-light endpoints for the sheet and predominantly PBE-light endpoints for the 1D structures. No final energy calculation requests forces or any further relaxation. The curves therefore describe the archived paths rather than the fully relaxed HSE06 elastic energies, and absolute energies are not used to rank the different compositions.

The three principal sampled gap maxima have energy differences of 0.133372, 0.186106 and 0.096612 eV/C for sheet $x$ tension, armchair-ribbon tension and zigzag-ribbon compression, respectively (Table S7 (original SI numbering)). Between nominal compression magnitudes of 19 and 20%, the zigzag-tube and zigzag-ribbon energies decrease by 20.751924 and 80.704130 meV/C, respectively, while their buckling and ovality increase (Figure S5 (Supplementary Information)). These adjacent structures have *different imposed strains*. Their energy decrease does not establish that a reshaped structure is favored over an unreshaped competitor at the same strain, nor does it determine an instability threshold, activation barrier, or elastic modulus.

Actual Gaussian widths are 0.05 eV for the 240 states and 0.01 eV for the 12 states (covering both the reshaped compression endpoints). The source cache has the full width adjustment history. Replacing the uncorrected relative energies with the printed corrected or electronic free convention alters them by at most 0.103972 or 0.207944 meV/C, respectively. These are algebraic differences and are therefore diagnostics rather than uncertainty bounds (i.e. they are not bounds on the convergence of a fixed-width SCF test or on the convergence of the thermodynamic free energies). In particular, the small differences between the total energy conventions do not establish the convergence of the individual electronic eigenvalues or band extrema with respect to the Gaussian occupation width. No independent occupation width convergence tests were performed on the archived electronic structures. The zigzag ribbon tensile energies are all still available, though their provisional zero is indicated in the figure and the entire branch is excluded from the reference-derived correlations.

<figure>
<img src="figures/SI_old_Figure_7.jpg" />
<figcaption>Figure S7. <strong>HSE06 total-energy differences along the archived deformation paths.</strong> Each tensile and compressive branch makes its own zero-strain calculation and carbon normalization. The stars denote the three principal sampled gap maxima, the squares the reshaped compression end points. The open dashed zig-zag ribbon tensile curve has a provisional zero geometry. All nominal magnitudes from 0 to 20% are shown at their actual signed strains. These single-point energies do not define the elastic constants, mechanical stability, or activation barriers. The occupation-width and energy-convention diagnostics are all present in the associated data.</figcaption>
</figure>

| Model and loading          | Actual strain (%) | $\Delta E_{\rm C}$ (eV/C) | $\Delta_{\mathcal K}$ (eV) | $\sigma$ (eV) |
|:---------------------------|------------------:|--------------------------:|---------------------------:|--------------:|
| Sheet $x$, tension         |         $+8.9964$ |                  0.133372 |                 $+0.14315$ |          0.05 |
| Armchair ribbon, tension   |         $+9.8772$ |                  0.186106 |                 $+0.38626$ |          0.01 |
| Zigzag ribbon, compression |         $-7.7087$ |                  0.096612 |                 $+0.11541$ |          0.05 |
| Zigzag tube, compression   |        $-19.0509$ |                  0.789105 |                 $-0.78775$ |          0.05 |
| Zigzag tube, compression   |        $-20.0503$ |                  0.768353 |                 $+0.58289$ |          0.01 |
| Zigzag ribbon, compression |        $-19.6173$ |                  0.912828 |                 $-0.81021$ |          0.05 |
| Zigzag ribbon, compression |        $-20.6096$ |                  0.832124 |                 $+1.25560$ |          0.01 |

Table S7. **Energy differences at selected gap maxima and compression endpoints.** The first three rows are the principal sampled gap maxima within nominal 0-14%; the rest are the comparisons of the nominal compression magnitudes 19 and 20%. Each $\Delta E_{\rm C}$ is referenced to its own loading branch. $\Delta_{\mathcal K}$ is the signed sampled band separation and $\sigma$ is the actual numerical Gaussian width. These are energy differences along different constrained geometries, not activation energies. Source: `deformation_energy_selected_points.csv`

# Discrete energy–gap tradeoffs

We now append to the signed band separations the actual strains, the deformation energies, and the geometry flags, the results of the canonical calculation path. The principal comparison contains 45 archived states: nominal magnitudes from 0 to 14% for sheet $x$ tension, armchair ribbon tension and zigzag ribbon compression. All of these are from the verified reference branches and have no recorded large shape/contact distance flags in this range (these screening criteria are not a stability certificate). For a given $g$, the minimum is taken over the calculated states with $\Delta_{\mathcal K}\geq g$. Missing targets are reported as unattained rather than extrapolated. The whole-cell energy numerator includes the hydrogen in the ribbons and is divided by the carbon number.

Table S8 (original SI numbering) shows both the branch-specific and the pooled minima. The pooled comparison is a comparison of costs against three different reference structures and does not in any way rank the absolute thermodynamic stability of the structures. Figure S9 (original SI numbering) also defines the discrete cost-gap frontier (i.e. no other principal state has both equal or lower cost and equal or greater separation, with at least one strict improvement). This frontier includes millielectronvolt-scale positive separations which still have a physical opening to be established through further electronic sampling. The complete 0–20% diagnostic tables contain all 252 states and their associated provisional reference, contact and shape flags; they are not used to expand the principal optimization window.

| Branch                    | Target (eV) |                   Nominal (%) | Actual (%) | Gap (eV) | $\Delta e_{\mathrm C}$ (meV) |
|:--------------------------|------------:|------------------------------:|-----------:|---------:|-----------------------------:|
| Sheet x tension           |        0.05 |                            +8 |    +7.9965 |  0.09194 |                      103.944 |
| Sheet x tension           |        0.10 |                            +9 |    +8.9964 |  0.14315 |                      133.372 |
| Sheet x tension           |        0.20 | Not reached in sampled window |            |          |                              |
| Armchair ribbon tension   |        0.05 |                            +7 |    +6.8805 |  0.05606 |                       91.026 |
| Armchair ribbon tension   |        0.10 |                            +8 |    +7.8794 |  0.15123 |                      119.651 |
| Armchair ribbon tension   |        0.20 |                            +9 |    +8.8783 |  0.26788 |                      151.454 |
| Zigzag ribbon compression |        0.05 |                            -6 |    -6.7163 |  0.05698 |                       68.002 |
| Zigzag ribbon compression |        0.10 |                            -7 |    -7.7087 |  0.11541 |                       96.612 |
| Zigzag ribbon compression |        0.20 | Not reached in sampled window |            |          |                              |
| Three-branch minimum      |        0.05 |                            -6 |    -6.7163 |  0.05698 |                       68.002 |
| Three-branch minimum      |        0.10 |                            -7 |    -7.7087 |  0.11541 |                       96.612 |
| Three-branch minimum      |        0.20 |                            +9 |    +8.8783 |  0.26788 |                      151.454 |

Table S8. **Minimum archived deformation costs for target sampled separations.** Branch-specific and pooled minima over nominal strains of 0–14%. Actual strains and gaps correspond to the lowest-energy archived state meeting each target. Energies are referenced to the respective unstrained branch, normalized per carbon, and do not represent continuous-strain optima.

As a further check on the normalization convention, we also reported the deformation energies of the three principal sampled gap maxima on a per-total-atom basis (including H atoms in the nanoribbons). For the sheet, armchair ribbon and zigzag ribbon, the respective compositions are C$_{6}$, C$_{48}$H$_2$, and C$_{48}$H$_4$. The corresponding deformation costs are 133.37, 178.66, and 89.18 meV per atom, as opposed to 133.37, 186.11, and 96.61 meV per carbon. The ordering of the three configurations is unchanged under the alternative normalization. It should be stressed that these are deformation costs relative to each structure’s own reference configuration and should not be taken as composition-independent formation energies or as the energies required to switch the system in an experiment.

<figure>
<img src="figures/SI_Figure_9.jpg" />
<figcaption>Figure S9. <strong>Discrete deformation-energy cost versus sampled band separation.</strong> The three principal loading branches are compared over nominal strains of 0–14%. Stars indicate branch-specific gap maxima, and black circles identify nondominated states offering the largest sampled separation at a given deformation cost. Dashed horizontal lines mark target separations. Overlapping bands are plotted at zero gap; connecting lines do not imply interpolated optima.</figcaption>
</figure>

# Matched-level excess energies of the relaxed nanotubes

We compare the six-carbon sheet with each of the 48 carbon tubes at the completed PBE-light and HSE06-light zero-label relaxation endpoints. The carbon species definitions are the same in each case; all calculations are single-spin-channel, scalar atomic ZORA, with a final numerical Gaussian width of 0.05 eV. The sheet mesh is $12\times12\times1$, and the tube meshes are $1\times1\times12$. All six logs report SCF and geometry convergence with the maximum final force component being no more than 0.002945 eV Å$^{-1}$. Each final printed fractional geometry and lattice matches the restart exactly at archived precision. The cache holds the exact energy strings, source line numbers, source hashes, calculation IDs and stage final geometries.

The excess $e_{\mathrm{excess}}=(E_{\mathrm{tube}}-8E_{\mathrm{sheet}})/48$ uses the final uncorrected total energy throughout. Carbon-normalized excesses and geometric descriptors are summarized in Table S9 (original SI numbering) and Figure S10 (original SI numbering). Tube radius is the mean perpendicular carbon distance from the centroidal axis parallel to the final periodic vector. Bond diversity is the coefficient of variation of unique periodic carbon pairs below 1.80 Å; the same graph is obtained with cutoffs from 1.60 to 2.00 Å. Every carbon has three carbon neighbors. Geometric descriptors refer to the energy calculation’s own relaxed endpoint. In particular, the HSE06-`light` tube structures are different from the PBE-`light` structures used for the production band calculations.

Replacing the primary uncorrected energy with the printed corrected or electronic free convention changes the excess by at most 0.06691 or 0.13381 meV/C, respectively. This is a test of the reported numerical energy convention, not of basis or mesh convergence. The excess encompasses all allowed structural relaxation (including axial period) and cannot be ascribed to any one isolated curvature energy, rolling barrier or bending rigidity. Different tube radii and orientations remain indistinguishable. No finite-temperature sheet/tube equilibrium is implied.

| Level       | Tube     | $e_{\rm excess}$ (meV/C) | $R$ (Å) | $\sigma_R$ (Å) | $D$ (%) |
|:------------|:---------|-------------------------:|--------:|---------------:|--------:|
| PBE-light   | Armchair |                  47.8357 | 5.78391 |        0.01184 | 1.62991 |
| PBE-light   | Zigzag   |                  65.8556 | 4.81831 |        0.04141 | 1.68849 |
| HSE06-light | Armchair |                  51.4642 | 5.74055 |        0.01334 | 1.67182 |
| HSE06-light | Zigzag   |                  71.0635 | 4.78275 |        0.04027 | 1.75521 |

Table S9. **Static tube excess energies and stage-specific geometry.** $R$ and $\sigma_R$ are the mean and population standard deviation of carbon radii; $D$ is the C–C bond-length coefficient of variation. Each tube is compared with the sheet at the same functional and carbon species settings.

<figure>
<img src="figures/SI_Figure_10.jpg" />
<figcaption>Figure S10. <strong>Static tube excess energies relative to the separately relaxed sheet.</strong> Each comparison uses a common functional and identical <code>light</code> carbon species settings. The radius and bond-length coefficient of variation (CV) are calculated from the corresponding energy calculation’s relaxed geometry. The excess includes all allowed structural relaxation; these two tube models do not separate curvature from chirality effects.</figcaption>
</figure>

# Tension–compression energy asymmetry

For the five eligible model/direction pairs, both loading signs are mapped onto the compression zero-state period and energy, $\varepsilon=L/L_{0,\mathrm c}-1$ and $u=(E-E_{0,\mathrm c})/N_{\mathrm C}$. The sheet and tube zero structures and energies match exactly between loading signs. The armchair-ribbon zero periods differ by only $3.0\times10^{-8}$ Å, its zero-coordinate RMS difference after translation is $3.20\times10^{-7}$ Å, and its tensile-minus-compressive zero-energy difference is 0.001436 meV/C. The zigzag ribbon is excluded because its tensile zero structure lacks verified force convergence.

Piecewise linear interpolation compares the two curves at equal $|\varepsilon|$ within their common support, using only the nominal 0–14% source states and never extrapolating. The common upper bound for all five pairs is 13.87269% actual strain. The infinitesimal lower cut-off ($7.98\times10^{-7}\%$) is due entirely to the armchair ribbon zero-period rounding. $$A(a)=u(+a)-u(-a),\quad
u_{\rm even}(a)=\frac{u(+a)+u(-a)}2,\quad
u_{\rm odd}(a)=\frac{A(a)}2.$$ The even/odd decomposition is an exact identity for the interpolated curves (not an assumption of harmonic elasticity). Using separate branch-zero references instead changes $A$ by at most 0.001432 meV/C over the comparison grid. The sensitivity envelopes in Figure S11 (original SI numbering) are formed by omitting one interior archived point at a time from either branch, keeping the endpoints, and taking the extrema of the resulting interpolants. Table S10 (original SI numbering) summarizes the tension–compression energy asymmetry at matched actual strain magnitudes of 3, 5, 10 and 13%. They are sensitivity envelopes for the finite grid, not statistical confidence intervals or rigorous bounds on the continuous energy curves.

Small-strain fits use $u(\varepsilon)=a_1\varepsilon+a_2\varepsilon^2+a_3\varepsilon^3$, and as a sensitivity check we also do the fit without the cubic term. The zero intercept is fixed by the reference, and $a_1$ is free. Only the original non-zero states within the actual magnitudes of 3, 4 and 5% are included in the fits (a 2% fit is excluded as it has no residual degrees of freedom). The separate free linear and quadratic fits are kept as diagnostics. The fit coefficients and residuals are given in the machine-readable tables. These describe the production single-point energies on their recorded geometry paths and should not be taken as relaxed HSE06 elastic constants or as phonon anharmonicity parameters.

| Model/direction |   $a=3\%$ |   $a=5\%$ |   $a=10\%$ |   $a=13\%$ |
|:----------------|----------:|----------:|-----------:|-----------:|
| Sheet $x$       | $-10.144$ | $-24.974$ | $-104.649$ | $-200.541$ |
| Sheet $y$       |  $+2.728$ |  $+2.753$ |  $-27.624$ |  $-80.194$ |
| Armchair tube   | $+14.954$ |  $+7.757$ |  $-38.996$ | $-116.896$ |
| Zigzag tube     | $+14.800$ | $+20.136$ |  $+14.785$ |  $-18.347$ |
| Armchair ribbon | $+10.109$ |  $+2.830$ |  $-44.478$ | $-121.014$ |

Table S10. **Tension–compression energy asymmetry at matched strain magnitudes.** The asymmetry ($A(a)=u(+a)-u(-a)$), in meV per carbon, is obtained from interpolated constrained-energy curves using a common reference for each model. Positive values indicate higher tensile deformation costs; negative values indicate higher compressive costs.

<figure>
<img src="figures/SI_Figure_11.jpg" />
<figcaption>Figure S11. <strong>Loading-sign asymmetry of the constrained deformation energies.</strong> (a) Common sampled interval. (b) Small-strain detail. Curves compare matched actual strain magnitudes by piecewise-linear interpolation; shading is the interior-point-omission sensitivity envelope. This comparison does not measure a loading–unloading loop, establish hysteresis or identify a phonon instability.</figcaption>
</figure>

# Electronic thermodynamics from the archived one-dimensional spectra

The 168 1D spectra cover four models (both loading signs and nominal magnitudes 0–20%. For each calculation the full $\Gamma$–$Z$ segment of the 1D BZ is computed. The other half of the BZ is provided by time-reversal symmetry. The normalized integration measure sums to one and spin degeneracy is included as a separate factor of two. The original SCF eigenvalues pass the corresponding $E(k)=E(-k)$ check to printed precision. We linearly interpolate each energy-ordered band between the stored k points. This gives us a continuous fixed spectrum approximation (no further DFT samples or adiabatic eigenvector tracking).

At each temperature the chemical potential conserves the total electron number. The zero-temperature chemical potential and band energy reference are obtained by globally filling the interpolated spectrum in energy (including metallic overlap). The procedure does not assume that every state of band n is filled. For numerical stability, charge neutrality is calculated as (conduction electron population - valence hole population) relative to the fixed index-filled reference and the thermal energy difference is integrated directly as the sum of the excitation and hole contributions. This avoids the subtraction of two very large and nearly equal all-electron totals at low temperature.

Using the moments $$M_j=2\sum_{\nu k}w_k(E_{\nu k}-\mu)^j f_{\nu k}(1-f_{\nu k}),$$ the fixed-electron-number heat capacity is $$\frac{C_{\mathrm{el}}}{k_{\mathrm B}}=
\frac{M_2-M_1^2/M_0}{(k_{\mathrm B}T)^2}.$$ The subtraction accounts for the temperature-dependent chemical potential. Entropy and the thermal band free energy correction are as per the main text equations. These quantities describe the reoccupation of a fixed electronic spectrum within the independent particle approximation. The thermal band free energy correction is not the total electronic free energy change, which would be obtained from self-consistent finite-temperature DFT, and the eigenvalue sum should not be substituted for the static DFT total energy.

The temperature grid is 50–800 K in 50 K steps. Integration uses energy subdivisions no wider than $4k_{\mathrm B}T$, 16-point Gauss–Legendre quadrature, and intervals split at the zero-temperature chemical potential. Thermal windows extend at least $32k_{\mathrm B}T$ around the chemical potential and beyond both edges of a gapped spectrum. A compact cache retains complete band dispersions that enter a 3 eV neighborhood of the zero-temperature chemical potential, with original band indices and counts of deeper filled states. The maximum omitted-charge bound at 800 K is below $1.8\times10^{-16}$ electrons per cell. Source paths and hashes connect the cache to the full archived band files.

The 8v/s 16pt quadrature tests at 50, 300, 600 and 800 K give max changes of less than $1.4\times10^{-11}\,k_{\mathrm B}$ per cell for entropy, $2.7\times10^{-10}\,k_{\mathrm B}$ per cell for heat capacity and $4.1\times10^{-15}$ eV per cell for the thermal band free energy. The electron count residuals are less than $6.8\times10^{-13}$ electrons per cell. Independent integration of the metallic and gapped raw band examples also confirms $C_{\mathrm{el}}=dU_{\mathrm{band}}/dT=T\,dS_{\mathrm{el}}/dT$. These checks confirm the specified numerical integration; they do not validate the physical completeness of the stored dispersions.

# Thermal trends and sensitivity to stored reciprocal-space resolution

Figs S12 (original SI numbering) and S13 (original SI numbering) show the thermal estimates and their sampling sensitivity. The stored paths are decimated by keeping every second or fourth point (always keeping both endpoints) and the full fixed count calculation and zero T reference are then repeated for each interpolant. Separately the original 24-point SCF spectra are reoccupied using their printed weights normalized to sum to one. Their discrete zero T filling allows for partial occupation of the final level as required. This coarse discrete spectrum will probably not have sufficient resolution to describe the low T electronic response and is purely a diagnostic comparison.

For each observable, the descriptive sensitivity screen will accept a difference no greater than the larger of 5% of the full path magnitude or an absolute floor: $10^{-5}\,k_{\mathrm B}$ per carbon for entropy and heat capacity, and $10^{-4}$ meV per carbon for the thermal band free energy. These are stated analysis choices, not error bars. Of the 480 principal ribbon strain-temperature combinations, seven entropy values fail the every-second-point screen: armchair nominal $+7\%$ at 100 K; zigzag nominal $-9\%$ at 50 K, $-10\%$ and $-11\%$ at 50 and 100 K, and $-12\%$ at 50 K. Main Figure 6 marks these cells. Coarser quarter-path comparisons do reveal some sensitivity, and it is important to remember that passing either screen does not rule out unresolved extrema between the original points. The provisional zigzag ribbon tensile branch remains flagged in the full data and is not included in the principal maps.

Table S11 (original SI numbering) summarizes the electronic entropy, heat capacity and thermal band free-energy correction at 300 and 600 K for the selected ribbon configurations. At 300 and 600 K the six selected zero, peak-gap and nominal 14% ribbon states all pass the three every-second-point screens. Their entropies also pass the every-fourth-point screen; the compressed zigzag ribbon at nominal $14\%$ strain magnitude fails the every-fourth-point sensitivity screens for heat capacity and thermal band free-energy correction at 300 K. The original SCF mesh fails the heat capacity screen for all six selected states at 300 k. These differences are precisely why the original sampling evidence must go with the small thermal quantities.

The armchair-ribbon electronic entropy does decrease with gap opening, but a scalar gap is not in itself a complete thermal descriptor. For the zigzag ribbon at 600 K the entropy is in fact slightly lower at the nominal $8\%$ compression ($0.00600\,k_{\mathrm B}$/C) than at the nominal -$7\%$ maximum gap geometry ($0.00625\,k_{\mathrm B}$/C). This ordering is maintained in both the decimated path comparisons and the discrete SCF comparison. The thermal occupations sample states near both band edges, so their phase-space distribution is also important. No temperature-dependent band renormalization is included.

| Ribbon/loading      | Nominal (%) | $T$ (K) | $S_{\rm el}/N_{\rm C}$ | $C_{\rm el}/N_{\rm C}$ | $\delta F_{\rm band}/N_{\rm C}$ |
|:--------------------|------------:|--------:|-----------------------:|-----------------------:|--------------------------------:|
| Armchair, tension   |        $+0$ |     300 |               0.010472 |               0.010297 |                     $-0.135983$ |
| Armchair, tension   |        $+0$ |     600 |               0.020787 |               0.020684 |                     $-0.539920$ |
| Armchair, tension   |       $+10$ |     300 |               0.000021 |               0.000156 |                     $-0.000061$ |
| Armchair, tension   |       $+10$ |     600 |               0.000846 |               0.003150 |                     $-0.008083$ |
| Armchair, tension   |       $+14$ |     300 |               0.000306 |               0.001228 |                     $-0.001372$ |
| Armchair, tension   |       $+14$ |     600 |               0.002228 |               0.004409 |                     $-0.032152$ |
| Zigzag, compression |        $+0$ |     300 |               0.006461 |               0.006629 |                     $-0.083030$ |
| Zigzag, compression |        $+0$ |     600 |               0.013646 |               0.015821 |                     $-0.340085$ |
| Zigzag, compression |        $-7$ |     300 |               0.002173 |               0.004483 |                     $-0.015207$ |
| Zigzag, compression |        $-7$ |     600 |               0.006254 |               0.007188 |                     $-0.126284$ |
| Zigzag, compression |       $-14$ |     300 |               0.007127 |               0.004500 |                     $-0.105271$ |
| Zigzag, compression |       $-14$ |     600 |               0.010966 |               0.007632 |                     $-0.340348$ |

Table S11. **Selected fixed-spectrum electronic thermal quantities.** Entropy and heat capacity are in $k_{\mathrm B}$ per carbon, and $\delta F_{\mathrm{band}}$ is in meV per carbon. Nominal strain labels identify archived geometries; actual strains are supplied in the data. All entries pass the stated sensitivity screen for retaining every second path point. These are electronic contributions only.

<figure>
<img src="figures/SI_Figure_12.jpg" />
<figcaption>Figure S12. <strong>Fixed-spectrum electronic thermal response of the principal ribbon branches.</strong> Armchair-ribbon tension (left) and zigzag-ribbon compression (right). Rows show electronic entropy (<span class="math inline"><em>S</em><sub>el</sub></span>), fixed-electron-number heat capacity (<span class="math inline"><em>C</em><sub>el</sub></span>), and thermal band free-energy correction (<span class="math inline"><em>δ</em><em>F</em><sub>band</sub></span>), normalized per carbon. White dotted lines mark the principal sampled gap maxima; gray cells fail the half-path sampling-sensitivity screen. All quantities are evaluated within a fixed-spectrum independent-particle approximation and exclude vibrational and temperature-induced structural effects.</figcaption>
</figure>

<figure>
<img src="figures/SI_Figure_13.jpg" />
<figcaption>Figure S13. <strong>Electronic entropy is sensitive to reciprocal-space resolution.</strong> The zero, principal maximum-gap and nominal-14% states of the armchair tensile (top) and zigzag compressive (bottom) ribbon branches are compared. The complete stored path, every-second-point and every-fourth-point interpolants each use a continuous piecewise-linear spectrum. The original 24-point SCF comparison uses discrete weights. Every curve conserves electron number and has its own consistently filled zero-temperature reference. Agreement of decimated interpolants is an internal sensitivity check, not proof of convergence beyond the stored eigenvalues.</figcaption>
</figure>

# Machine-readable data and reproduction

contains the 252 canonical spectra along with source paths, electron counts, strain, extrema and provenance flags; `all_band_runs.csv` contains the 25 auxiliary runs. The `frontier_bands.npz` cache and manifest contain the exact eigenvalues and band indices as plotted. Representative geometry inputs allow for structure/figure regeneration.

The `band_competition_frontier.npz` cache and manifest retain bands $n-2$ through $n+3$, occupations, fractional wavevectors, declared segment identities, and the original row numbers for all 252 runs. The accompanying `band_competition_*.csv` tables report sampled extrema, the endpoint comparisons and the changes between adjacent archived states. The `mulliken_frontier.npz` cache and manifest preserve signed atom- and angular-momentum-resolved state weights on the original SCF grids for 171 of the sources (all 168 1D runs and sheet $x$ tension at nominal 0, 1 and 2%). The sheet populations at the principal gap maximum are not available. The availability, state, extrema, and atom tables all retain the source provenance and the complete near-degenerate groups at 1 meV with a 0.1 meV sensitivity comparison. These are not dense path fat bands; the total p weight does not separate $p_x$, $p_y$, $p_z$ and does not establish pi character.

`bond_geometry.npz` cache holds the exact original geometry text (including lattices, fractional coordinates and species) for all 252 inputs, plus the source paths and SHA256 hashes in its manifest. The `bond_summary.csv`, `bond_atoms.csv`, `bond_edges.csv` and `bond_rings.csv` files contain the cell, site, edge and ring family descriptors respectively. The reference graphs, the selected state comparisons, the descriptive ranks and the validation records are all stored separately. The `shape_geometry.csv` file and the JSON metadata contain the shape metrics and definitions. The derived data includes provisional-geometry and provisional-reference flags.

The compressed contains the final HSE energy strings, source line numbers, log hashes, executed inputs, width histories and joined geometry descriptors. The summary, selected point, branch audit, endpoint and correlation tables all contain the 252 states and the explicit provenance flags.

Scripts , , , , and all regenerate their analyses from the bundled caches without any new DFT. The associated plotting scripts simply replot the figures (e.g. for Figure S7 (Supplementary Information)). The repository README file has the necessary dependencies and commands. To re-extract the source data, the referenced repository snapshot is needed. The complete loading-dependent band-separation sweeps over the nominal 0–20% strain interval are presented in Tables S12 (original SI numbering) and S13 (original SI numbering) for the biphenylene sheet, Tables S14 (original SI numbering) and S15 (original SI numbering) for the nanotubes, and Tables S16 (original SI numbering) and S17 (original SI numbering) for the nanoribbons. All six tables use the same canonical CSV as the electronic figures.

The thermodynamic extension comprises , , and along with their corresponding compact source caches and validation records. The analyses are reproduced by scripts , , and ; is used to generate the combined main figure. All of the quantities are derived from existing outputs and no new DFT or vibrational data is required.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -1.30998 |     0.0000 |                   -1.30998 |
|             1 |     -1.0033 |                   -1.57473 |     0.9967 |                   -0.67463 |
|             2 |     -2.0032 |                   -1.76708 |     1.9966 |                   -0.17259 |
|             3 |     -3.0032 |                   -2.06652 |     2.9966 |                   -0.18045 |
|             4 |     -4.0032 |                   -2.27410 |     3.9966 |                   -0.18754 |
|             5 |     -5.0031 |                   -2.45133 |     4.9965 |                   -0.19224 |
|             6 |     -6.0031 |                   -2.62029 |     5.9965 |                   -0.18242 |
|             7 |     -7.0031 |                   -2.84403 |     6.9965 |                   -0.05140 |
|             8 |     -8.0030 |                   -3.11028 |     7.9965 |                    0.09194 |
|             9 |     -9.0030 |                   -3.32184 |     8.9964 |                    0.14315 |
|            10 |    -10.0030 |                   -3.53593 |     9.9964 |                    0.09507 |
|            11 |    -11.0029 |                   -3.71654 |    10.9964 |                    0.03575 |
|            12 |    -12.0029 |                   -3.90308 |    11.9963 |                   -0.04441 |
|            13 |    -13.0029 |                   -4.09814 |    12.9963 |                   -0.10062 |
|            14 |    -14.0028 |                   -4.24133 |    13.9963 |                   -0.14954 |
|            15 |    -15.0028 |                   -4.18366 |    14.9962 |                   -0.19972 |
|            16 |    -16.0028 |                   -4.10722 |    15.9962 |                   -0.24659 |
|            17 |    -17.0027 |                   -4.01882 |    16.9962 |                   -0.28789 |
|            18 |    -18.0027 |                   -3.92206 |    17.9961 |                   -0.32386 |
|            19 |    -19.0027 |                   -3.80270 |    18.9961 |                   -0.53253 |
|            20 |    -20.0026 |                   -3.64809 |    19.9961 |                   -0.58662 |

Table S12. **Sheet: x loading.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -1.30998 |     0.0000 |                   -1.30998 |
|             1 |     -0.9949 |                   -0.71831 |     1.0053 |                   -1.48717 |
|             2 |     -1.9949 |                   -0.18861 |     2.0053 |                   -1.56378 |
|             3 |     -2.9950 |                   -0.20667 |     3.0054 |                   -1.65066 |
|             4 |     -3.9950 |                   -0.22633 |     4.0054 |                   -1.79395 |
|             5 |     -4.9951 |                   -0.24746 |     5.0055 |                   -2.00581 |
|             6 |     -5.9951 |                   -0.26800 |     6.0055 |                   -2.08552 |
|             7 |     -6.9952 |                   -0.29030 |     7.0056 |                   -2.16598 |
|             8 |     -7.9952 |                   -0.31619 |     8.0056 |                   -2.24067 |
|             9 |     -8.9953 |                   -0.31056 |     9.0057 |                   -2.31259 |
|            10 |     -9.9953 |                   -0.31353 |    10.0057 |                   -2.38552 |
|            11 |    -10.9954 |                   -0.41837 |    11.0058 |                   -2.47250 |
|            12 |    -11.9954 |                   -0.52218 |    12.0058 |                   -2.65673 |
|            13 |    -12.9955 |                   -0.64557 |    13.0059 |                   -2.72907 |
|            14 |    -13.9955 |                   -0.78483 |    14.0059 |                   -2.79037 |
|            15 |    -14.9956 |                   -0.94564 |    15.0060 |                   -2.94247 |
|            16 |    -15.9956 |                   -1.12647 |    16.0060 |                   -2.85283 |
|            17 |    -16.9957 |                   -1.31686 |    17.0061 |                   -2.83625 |
|            18 |    -17.9957 |                   -1.52911 |    18.0061 |                   -2.81557 |
|            19 |    -18.9958 |                   -1.79306 |    19.0062 |                   -2.89855 |
|            20 |    -19.9958 |                   -1.78813 |    20.0062 |                   -2.86905 |

Table S13. **Sheet: y loading.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -1.27032 |     0.0000 |                   -1.27032 |
|             1 |     -1.1074 |                   -1.45099 |     0.8905 |                   -1.13890 |
|             2 |     -2.1063 |                   -1.66433 |     1.8894 |                   -0.88280 |
|             3 |     -3.1052 |                   -1.97912 |     2.8883 |                   -0.31789 |
|             4 |     -4.1041 |                   -2.16754 |     3.8872 |                    0.00188 |
|             5 |     -5.1030 |                   -2.31440 |     4.8861 |                    0.00865 |
|             6 |     -6.1019 |                   -2.49718 |     5.8850 |                    0.00710 |
|             7 |     -7.1009 |                   -2.74044 |     6.8840 |                    0.00385 |
|             8 |     -8.0998 |                   -2.90491 |     7.8829 |                   -0.01252 |
|             9 |     -9.0987 |                   -3.11705 |     8.8818 |                   -0.13108 |
|            10 |    -10.0976 |                   -3.29656 |     9.8807 |                   -0.17977 |
|            11 |    -11.0965 |                   -3.49138 |    10.8796 |                   -0.23417 |
|            12 |    -12.0954 |                   -3.70414 |    11.8785 |                   -0.30899 |
|            13 |    -13.0943 |                   -3.75572 |    12.8774 |                   -0.38383 |
|            14 |    -14.0933 |                   -3.68215 |    13.8764 |                   -0.52957 |
|            15 |    -15.0922 |                   -3.57071 |    14.8753 |                   -0.63113 |
|            16 |    -16.0911 |                   -3.42793 |    15.8742 |                   -0.69457 |
|            17 |    -17.0900 |                   -3.28648 |    16.8731 |                   -0.74122 |
|            18 |    -18.0889 |                   -3.10677 |    17.8720 |                   -0.78584 |
|            19 |    -19.0878 |                   -2.54968 |    18.8709 |                   -0.80622 |
|            20 |    -20.0868 |                   -2.15591 |    19.8698 |                   -0.75747 |

Table S14. **Armchair nanotube.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -0.14944 |     0.0000 |                   -0.14944 |
|             1 |     -1.0622 |                   -0.19671 |     0.9366 |                   -0.02522 |
|             2 |     -2.0616 |                   -0.24242 |     1.9359 |                   -0.05722 |
|             3 |     -3.0609 |                   -0.24226 |     2.9353 |                   -0.16850 |
|             4 |     -4.0603 |                   -0.18026 |     3.9347 |                   -0.26033 |
|             5 |     -5.0597 |                   -0.26473 |     4.9340 |                   -0.31030 |
|             6 |     -6.0590 |                   -0.32791 |     5.9334 |                   -0.35088 |
|             7 |     -7.0584 |                   -0.40796 |     6.9328 |                   -0.38888 |
|             8 |     -8.0578 |                   -0.45266 |     7.9322 |                   -0.42050 |
|             9 |     -9.0572 |                   -0.33382 |     8.9315 |                   -0.44962 |
|            10 |    -10.0565 |                   -0.20614 |     9.9309 |                   -0.47606 |
|            11 |    -11.0559 |                   -0.05812 |    10.9303 |                   -0.50289 |
|            12 |    -12.0553 |                    0.01101 |    11.9296 |                   -0.52539 |
|            13 |    -13.0547 |                    0.01607 |    12.9290 |                   -0.55042 |
|            14 |    -14.0540 |                    0.00315 |    13.9284 |                   -0.57324 |
|            15 |    -15.0534 |                   -0.10642 |    14.9278 |                   -0.55341 |
|            16 |    -16.0528 |                   -0.24945 |    15.9271 |                   -0.44840 |
|            17 |    -17.0521 |                   -0.38967 |    16.9265 |                   -0.32795 |
|            18 |    -18.0515 |                   -0.62575 |    17.9259 |                    0.24724 |
|            19 |    -19.0509 |                   -0.78775 |    18.9252 |                    0.52848 |
|            20 |    -20.0503 |                    0.58289 |    19.9246 |                    0.67634 |

Table S15. **Zigzag nanotube.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -1.24510 |     0.0000 |                   -1.24510 |
|             1 |     -1.1106 |                   -1.50029 |     0.8872 |                   -1.02513 |
|             2 |     -2.1094 |                   -1.70189 |     1.8861 |                   -0.63974 |
|             3 |     -3.1083 |                   -1.89492 |     2.8850 |                   -0.07462 |
|             4 |     -4.1072 |                   -2.11179 |     3.8839 |                   -0.00480 |
|             5 |     -5.1061 |                   -2.29385 |     4.8827 |                    0.00065 |
|             6 |     -6.1050 |                   -2.46615 |     5.8816 |                    0.00233 |
|             7 |     -7.1039 |                   -2.67533 |     6.8805 |                    0.05606 |
|             8 |     -8.1027 |                   -2.92186 |     7.8794 |                    0.15123 |
|             9 |     -9.1016 |                   -3.12648 |     8.8783 |                    0.26788 |
|            10 |    -10.1005 |                   -3.31467 |     9.8772 |                    0.38626 |
|            11 |    -11.0994 |                   -3.50756 |    10.8760 |                    0.34077 |
|            12 |    -12.0983 |                   -3.69220 |    11.8749 |                    0.29453 |
|            13 |    -13.0972 |                   -3.89945 |    12.8738 |                    0.25395 |
|            14 |    -14.0960 |                   -4.11962 |    13.8727 |                    0.22062 |
|            15 |    -15.0949 |                   -4.21859 |    14.8716 |                    0.19377 |
|            16 |    -16.0938 |                   -4.17472 |    15.8705 |                    0.17307 |
|            17 |    -17.0927 |                   -4.09924 |    16.8693 |                    0.15908 |
|            18 |    -18.0916 |                   -4.00164 |    17.8682 |                    0.15140 |
|            19 |    -19.0905 |                   -3.90761 |    18.8671 |                    0.15259 |
|            20 |    -20.0893 |                   -3.78288 |    19.8660 |                    0.16430 |

Table S16. **Armchair ribbon.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.

|               |             |                            |            |                            |
|--------------:|------------:|---------------------------:|-----------:|---------------------------:|
|       Nominal | Compression |                            |    Tension |                            |
| magnitude (%) |  Actual (%) | $\Delta_{\mathcal K}$ (eV) | Actual (%) | $\Delta_{\mathcal K}$ (eV) |
|             0 |      0.0000 |                   -0.49973 |     0.0000 |       -0.49998$^{\dagger}$ |
|             1 |     -1.7544 |                   -0.43880 |     0.2186 |     -0.50563$^{\dagger *}$ |
|             2 |     -2.7468 |                   -0.37176 |     1.2109 |                   -0.52696 |
|             3 |     -3.7392 |                   -0.23992 |     2.2031 |       -0.53273$^{\dagger}$ |
|             4 |     -4.7316 |                   -0.17194 |     3.1954 |       -0.52285$^{\dagger}$ |
|             5 |     -5.7239 |                   -0.01357 |     4.1877 |                   -0.49824 |
|             6 |     -6.7163 |                    0.05698 |     5.1799 |                   -0.47226 |
|             7 |     -7.7087 |                    0.11541 |     6.1722 |                   -0.41756 |
|             8 |     -8.7011 |                    0.02538 |     7.1644 |                   -0.39799 |
|             9 |     -9.6935 |                    0.00025 |     8.1567 |                   -0.37530 |
|            10 |    -10.6858 |                    0.01023 |     9.1489 |                   -0.34421 |
|            11 |    -11.6782 |                    0.01347 |    10.1412 |                   -0.28877 |
|            12 |    -12.6706 |                   -0.00248 |    11.1334 |                   -0.21082 |
|            13 |    -13.6630 |                   -0.05006 |    12.1257 |                   -0.16100 |
|            14 |    -14.6554 |                   -0.09209 |    13.1179 |                   -0.06783 |
|            15 |    -15.6477 |                   -0.24841 |    14.1102 |                    0.00555 |
|            16 |    -16.6401 |                   -0.38216 |    15.1025 |                    0.00014 |
|            17 |    -17.6325 |                   -0.51311 |    16.0947 |                    0.00477 |
|            18 |    -18.6249 |                   -0.64148 |    17.0870 |                    0.00344 |
|            19 |    -19.6173 |                   -0.81021 |    18.0792 |                    0.00080 |
|            20 |    -20.6096 |                    1.25560 |    19.0715 |                    0.00376 |

Table S17. **Zigzag ribbon.** Complete signed sampled separations. Nominal magnitude is the directory label; the actual strains use the corresponding branch zero-input period. Negative separations mean overlap. The zero-label calculation is repeated in each branch as archived. A dagger marks an unverified precursor force convergence; an asterisk marks an unmatched relaxation endpoint.
