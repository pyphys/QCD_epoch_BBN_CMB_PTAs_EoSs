# Data for Figs. 1 to 5 of "How BBN, the CMB and PTAs can constrain the QCD epoch in the early Universe" (O. Ferreira, arXiv:[XXXX.XXXXX])

[![License: GPL v3](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

This repository contains the data needed to draw all figures of the paper (Figs. 1 to 5), and a notebook, `plot_figures.ipynb`, that
draws them. The notebook reads the files in `data/` and computes only what the plots need: credible regions and
bands of the equation of state (EoS). It does not recompute the EoSs or the likelihoods.

* Fig. 1: constraints on the EoS of the QCD epoch, $w(T)=p/\varepsilon$, from BBN + CMB and from the NANOGrav
  15-year data (NG15), at zero total lepton number, for the normal ordering of the neutrino masses. Calling
  `figure_1("IH")` in the notebook gives the same figure for the inverted ordering (Fig. 4 of the paper).
* Fig. 2: credible regions of the lepton flavour asymmetries from NG15, and those expected for an SKA-era pulsar
  timing array.
* Fig. 3: $w(T)$ of the 140 EoSs of the ensemble, and where the descriptions of QCD are joined.
* Fig. 5: the EoSs along the directions allowed by BBN + CMB, if these directions continued beyond the region where
  the constraints have been computed.

Requirements: Python 3 with `numpy`, `scipy` and `matplotlib` (tested with numpy 2.4, scipy 1.17, matplotlib 3.10).
The notebook runs in less than a minute and needs about 2 GB of memory. It saves the figures to `figures/`.

## Notation

* $\ell_\alpha = (n_{\alpha^-} - n_{\alpha^+} + n_{\nu_\alpha} - n_{\bar\nu_\alpha})/s$: asymmetry of lepton flavour
  $\alpha = e, \mu, \tau$, per unit entropy.
* Zero total lepton number: $\ell_e + \ell_\mu + \ell_\tau = 0$. The plane of flavour compositions is spanned by
  $s = \ell_e + \ell_\mu = -\ell_\tau$ and $d = \ell_e - \ell_\mu$, so that $\ell_e = (s+d)/2$ and
  $\ell_\mu = (s-d)/2$. The prior range is $|s| \le 1$, $|d| \le 0.6$.
* $T_{\rm er}$: temperature at which neutrino oscillations erase the asymmetries. Below it the plasma follows the
  Standard Model (SM). We use $T_{\rm er}$ between 10 and 30 MeV.
* Units: MeV ($\hbar = c = k_B = 1$).

## Contents

| File | Content | Used in |
|---|---|---|
| `plot_figures.ipynb` | notebook that draws Figs. 1 to 5 | |
| `data/eos_ensemble/` | the EoS ensemble: one table per flavour composition, and `index.csv` | Fig. 3, and Fig. 1 through `eos_w_grid.npz` |
| `data/eos_w_grid.npz` | $w(T)$ of the ensemble on one temperature grid, on the whole plane | Figs. 1, 4 and 5 |
| `data/sm_w.csv` | $w(T)$ of the SM at zero chemical potential | Figs. 1, 3, 4 and 5 |
| `data/ng15_lnL_flavour_plane.npz` | NG15 log-likelihood on the plane, for each $T_{\rm er}$ | Figs. 1 and 4 |
| `data/pta_posterior_quadrant.npz` | PTA likelihoods on the plane, all other parameters integrated over | Fig. 2 |
| `data/bbn_cmb_domcke2025_L0.npz` | BBN + CMB grid of Domcke et al. (arXiv:2510.02438), in our variables | Figs. 1, 2, 4 and 5 |
| `data/pion_condensation.npz` | where pions condense on the plane | Figs. 1, 2, 4 and 5 |

### `data/eos_ensemble/`

One CSV file per flavour composition, named `eos_s{s}_d{d}.csv`. Each file gives the EoS along the cosmic trajectory
of that composition, from 20 GeV down to 10 MeV. The rows run from high to low energy density. The first lines start
with `#` and give the composition. Columns:

| Column | Unit | Meaning |
|---|---|---|
| `T` | MeV | temperature |
| `eps`, `p` | MeV$^4$ | energy density and pressure of the whole plasma |
| `s` | MeV$^3$ | entropy density |
| `muB`, `muQ` | MeV | baryon and electric-charge chemical potentials |
| `mu_e`, `mu_mu`, `mu_tau` | MeV | lepton-flavour chemical potentials, equal to the neutrino chemical potentials; the charged lepton $\alpha^-$ has $\mu_\alpha - \mu_Q$ |
| `eps_qcd`, `p_qcd`, `s_qcd` | MeV$^4$, MeV$^4$, MeV$^3$ | QCD part of `eps`, `p`, `s`, including its part at zero chemical potential |
| `source` | | description of QCD used at that temperature (see below) |
| `valid` | 0/1 | 1 if the description of QCD is valid at that point and the equations were solved to tolerance |

Values of `source`. Except for `fist_hrg`, the QCD part at zero chemical potential is that of the SM; `source` says
how its dependence on the chemical potentials is computed.

| `source` | Description of QCD |
|---|---|
| `free` | free quarks (u, d, s, c, b), $T \gtrsim 750$ MeV |
| `taylor+free` | interpolation between `taylor` and `free`, 650–750 MeV |
| `taylor` | lattice QCD, 4th-order Taylor expansion in the chemical potentials (with the free c, b quarks) |
| `fist_hrg`, `fist_hrg+taylor` | full hadron resonance gas (Thermal-FIST) below 30 MeV, and its interpolation with `taylor` between 30 and 40 MeV (compositions without a pion condensate) |
| `fist_diff` | hadron resonance gas (Thermal-FIST) with a pion condensate, used as a difference to the SM: SM + HRG($\ell$) − HRG(0), below 155 MeV |
| `blend` | interpolation between `fist_diff` and `taylor`, 155–178 MeV |

`index.csv` lists every table with $\ell_e$, $\ell_\mu$, $\ell_\tau$, $s$, $d$, the description of QCD (`qcd`:
`lattice`, without a pion condensate, or `fist`, with one) and its role. The 140 nodes of the ensemble in the
quadrant $s \ge 0$, $d \ge 0$ are
$s \in \{0, 0.02, 0.04, 0.06, 0.07, 0.08, 0.1, 0.15, 0.2, 0.3, 0.45, 0.6, 0.8, 1\}$ and
$d \in \{0, 0.03, 0.06, 0.1, 0.15, 0.2, 0.3, 0.4, 0.5, 0.6\}$. For 136 of them (`role = grid`) the table is the
full solution. At the other four (`role = interpolated`), $(s, d) = (0.2, 0.3), (0.3, 0.06), (0.45, 0.5), (1, 0.2)$,
the solver did not converge. Their tables have only the columns `T` and `w`, interpolated linearly in $d$ at fixed $s$
and $T$ between the two neighbouring nodes, which the header of each file names. The same interpolation gives their
spectra in the paper. The other five tables are checks and are not used in the figures. Three are at $d < 0$, for the
exchange of electrons and muons, and two lie between the nodes.

### `data/eos_w_grid.npz`

| Key | Shape | Meaning |
|---|---|---|
| `T` | (500,) | temperature grid, 10–1000 MeV, logarithmic |
| `s_nodes`, `d_nodes` | (27,), (19,) | nodes of the ensemble on the whole plane |
| `w` | (27, 19, 500) | $w = p/\varepsilon$ at each node, interpolated in $\ln T$ from the tables in `eos_ensemble/` |
| `filled_nodes` | (4, 2) | $(s, d)$ of the four interpolated nodes (`role = interpolated` in `index.csv`) |

The rest of the plane follows from the quadrant $s \ge 0$, $d \ge 0$ by symmetry: $w(-s, -d) = w(s, d)$ is exact (all
chemical potentials change sign), and we use $w(s, -d) = w(s, d)$ (exchange of electrons and muons), which the check
tables satisfy to $|\Delta w| \le 0.004$.

### `data/sm_w.csv`

Columns `T` [MeV] and `w`: SM at zero chemical potential, from the effective degrees of freedom of Saikawa & Shirai
(arXiv:1803.01038), on the grid `T` of `eos_w_grid.npz`, continued with the same spacing up to 2 GeV.

### `data/ng15_lnL_flavour_plane.npz`

| Key | Shape | Meaning |
|---|---|---|
| `s`, `d` | (401,), (241,) | fine grid over the prior range |
| `T_er` | (5,) | 10, 15, 20, 25, 30 MeV |
| `lnL` | (401, 241, 5) | log-likelihood of the NG15 free spectrum (14 bins, Hellings–Downs correlated), for the causal tail of each composition, marginalised over its amplitude with a log-uniform prior; arbitrary constant |
| `valid` | (401, 241) | points inside the region covered by the nodes |

The spectrum of a composition between the nodes is interpolated linearly in $(s, d)$. The notebook smooths $\ln L$
along $s$ where pions condense, $|s| > 0.1$ (Gaussian kernel, width rising from 0 to 0.06 between $|s| = 0.1$ and
0.3), before drawing the regions. There $\ln L$ is flat along $s$, and the smoothing removes small oscillations that come
from the interpolation. It changes $\ln L$ by at most 0.03.

### `data/pta_posterior_quadrant.npz`

Likelihood $L(s, d)$ (not its logarithm, arbitrary normalisation) on the quadrant $s \ge 0$, $d \ge 0$. The amplitude
of the causal tail (log-uniform prior), $T_{\rm er}$ (uniform, 10–30 MeV) and, where included, the SMBHB background
(its prior) are integrated over. The spectrum is even in $s$ and in $d$, so the quadrant gives the whole plane.

| Key | Shape | Meaning |
|---|---|---|
| `s`, `d` | (41,), (25,) | grid on the quadrant |
| `ng15`, `ng15_smbhb` | (41, 25) | NG15, causal tail alone and with the SMBHB background |
| `ska`, `ska_smbhb` | (41, 25) | SKA-era array (200 pulsars, 20 years, pulsar noise known), for noise-free simulated data generated at $\ell_\alpha = 0$; without SMBHB, and with an SMBHB background that the simulated data contain at the mean of its prior |

### `data/bbn_cmb_domcke2025_L0.npz`

The grids of zero total lepton number of Domcke, Escudero, Fernandez Navarro & Sandner, arXiv:2510.02438 (method of
arXiv:2502.14960; public data of COFLASY-C, github.com/mariofnavarro/COFLASY, branch COFLASY-C, commit 1e5e26e).
Their initial neutrino chemical potentials at 20 MeV are converted to our $\ell_\alpha$. Keys, for `h` = `NH`
(normal ordering) and `IH` (inverted):

| Key | Meaning |
|---|---|
| `{h}_l_e`, `{h}_l_mu` | asymmetries of each grid point |
| `{h}_Neff`, `{h}_Yp` | $N_{\rm eff}$ and the helium fraction $Y_P$ after the flavour equilibration |
| `Yp_obs`, `Yp_sigma`, `Neff_obs`, `Neff_sigma` | observed values: $Y_P = 0.245 \pm 0.003$, $N_{\rm eff} = 2.99 \pm 0.17$ |
| `chi2_min` | minimum of $\chi^2$ over all their grids and both orderings |

$\Delta\chi^2 = [(Y_P - 0.245)/0.003]^2 + [(N_{\rm eff} - 2.99)/0.17]^2 - \chi^2_{\rm min}$, interpolated linearly
between the grid points. A composition is excluded if $\Delta\chi^2 > 5.99$. Outside the convex hull of the grid
points there are no BBN + CMB results. If you use this file, please cite arXiv:2510.02438 and arXiv:2502.14960.

### `data/pion_condensation.npz`

`rmax` (21, 29): maximum of $|\mu_Q|/m_\pi$ below $T = 160$ MeV, along the trajectory computed with lattice QCD, on
the grid `l_e` (29,) × `l_tau` (21,) of zero total lepton number. Pions condense where `rmax` ≥ 1; the curves in the
figures are `rmax` = 1. To place a point on the plane, use $s = -\ell_\tau$ and $d = 2\ell_e + \ell_\tau$.

## Attribution

If you use these data or the notebook, please cite the paper: [REFERENCE / INSPIRE texkey].

The BBN + CMB results in `data/bbn_cmb_domcke2025_L0.npz` come from the public data of COFLASY
(github.com/mariofnavarro/COFLASY, branch COFLASY-C, commit 1e5e26e). If you use this file, please cite

* V. Domcke, M. Escudero, M. Fernandez Navarro and S. Sandner, "Lepton Flavour Asymmetries: from the early Universe
  to BBN", JHEP 06 (2025) 137, arXiv:2502.14960;
* V. Domcke, M. Escudero, M. Fernandez Navarro and S. Sandner, "A Limit on the Total Lepton Number in the Universe
  from BBN and the CMB", JCAP 02 (2026) 017, arXiv:2510.02438.

## License

This repository is distributed under the GNU General Public License v3.0 (see `LICENSE`), except for
`data/bbn_cmb_domcke2025_L0.npz`. That file contains results of Domcke et al. converted to our variables, and remains
subject to the terms of its authors. The COFLASY repository has no license file, and its only stated condition is
the citation of the two papers above.
