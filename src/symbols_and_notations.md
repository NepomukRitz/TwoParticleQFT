# Overview of symbols and notations used throughout these pages

The tables on this page provide an overview of the main symbols and notations used throughout this documentation. We also mention differences to other common conventions in the literature.

## Basic objects

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| Bare propagator | $G_0$ | $G^{0}$ |
| Hartree-shifted bare propagator | $G_{0,\mathrm{H}}$ | $\widetilde{G}_0$, $G_0^{\mathrm{HF}}$ |
| Dressed propagator | $G$ | $g$ (local) |
| Single-particle density matrix (occupation per spin) | $n_{o_2 o_1}$ ($n_o$, $n$) | $\rho_{o_2 o_1}$, $\langle c^\dagger_{o_1} c_{o_2} \rangle$ |
| Bubble (i.e. propgator pair) | $\chi_0$ | $\chi^{0}$, $\Pi$, $(GG)$ |
| Self-energy | $\Sigma$ | - |
| Hartree (static) self-energy | $\Sigma_{\mathrm{H}}$ | $\Sigma^{\mathrm{H}}$, $\Sigma_\infty$, $\Sigma^{\mathrm{static}}$ |
| Dynamic (decaying) self-energy | $\Sigma_{\mathrm{dyn}}$ | $\widetilde{\Sigma}$, $\Sigma^{\mathrm{dyn}}$ |
| Bare four-point vertex | $F_0$ | $U$, $V$, $\Gamma_{0}$, $\Gamma^{0}$, $f$ (for dual fermions) |
| Full four-point vertex | $F$ | $\Gamma$, $\Gamma^{(4)}$, $\Gamma^*$, $f$ (local), $V$, $L^X$ |
| Four-point Green's function | $G^{(4)}$ | $g^{(4)}$ (local), $G_2$ |

## Parquet theory

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| two-particle channels | $\overline{ph}$, $pp$, $ph$ | ($a$, $p$, $t$), ($x$, $p$, $d$), (ph,cr; pp; ph,d), ($u$,$s$,$t$) |
| two-particle reducible vertex in channel $r$ | $\Phi^r$ | $\gamma_r$, $\phi_r$, $\Phi_r$ |
| two-particle irreducible vertex in channel $r$ | $\Gamma^r$ | $I_r$, $\Gamma_r$ |
| fully irreducible vertex | $\Lambda$ | $R$, $\tilde{\Lambda}$, $\mathcal{I}$, $\Lambda_{2\mathrm{PI}}$ |

## Single boson exchange (SBE) theory

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| $U$-reducible vertex in channel $r$ | $\Delta^r$ | $\nabla_r$, ($\mathcal{M}$, $\mathcal{C}$, $\mathcal{S}$) |
| $U$-irreducible vertex in channel $r$ | $T^r$ | $\phi^r$, $\mathcal{I}^r$ |
| fully $U$-irreducible vertex | $\Lambda^{U}$ | $\phi^{U_\mathrm{irr}}$, $\phi^\mathrm{firr}$, $\Lambda^{\mathrm{Uirr}}$, $\Lambda_{U \mathrm{irr}}$, $\mathcal{I}_{U \mathrm{irr}}$, $\Phi^\mathrm{Uirr}$ |
| screened interaction in channel $r$ | $W^r$ | $w_r$, $\eta_r$, $W_r$, $D^r$ |
| Hedin vertices in channel $r$ | ($\gamma^r$, $\overline{\gamma}^r$) | ($\lambda_r$, $\bar{\lambda}_r$), ($\Lambda_r$, $\bar{\Lambda}_r$), ($h^r$, $\bar{h}^r$) |
| polarization in channel $r$ | $P^r$ | $\Pi_r$, $\pi_r$, $P_r$ |
| dynamic (decaying) part of the screened interaction | $\widetilde{W}^r$ | - |
| dynamic (decaying) part of the Hedin vertices in channel $r$ | ($\widetilde{\gamma}^r$, $\widetilde{\overline{\gamma}}^r$) | - |
| one bubble insertion into the $ph$ ladder, as a linear map | $M$ | - |

## Fluctuation exchange (FLEX) approximation

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| second-order contribution to the vertex in channel $r$ | $\Phi^r_{(2)}$ | $\Phi^{(1)}$ (for $ph$, on the $GW$ page) |
| crossing of the two odd / the two even legs | $\mathcal{C}_{13}$, $\mathcal{C}_{24}$ | - |
| cross term of channel $r$ in the self-energy | $\Sigma^r_\times$ | - |
| $GW$-type self-energy of channel $r$ | $\Sigma^r_{GW}$ | - |
| density / magnetic susceptibility | $\chi_d$, $\chi_m$ | $\chi_c$, $\chi_\mathrm{ch}$ (charge) / $\chi_s$, $\chi_\mathrm{sp}$ (spin) |

## Frequency and momentum parametrizations

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| bosonic frequency | $\omega$ | $\Omega$, $\bar{\omega}$, $\bar{\nu}$ |
| fermionic frequency | $\nu$ | $\omega$ |
| bosonic momentum | $\mathbf{q}$ | $\mathbf{Q}$ |
| fermionic momentum | $\mathbf{k}$ | - |


## Keldysh formalism

| Object | Symbol used here | Other commonly used symbols |
|:-------|------------------|----------------------|
| contour indices | $c_i \in \{-, +\}$ | $j_i$ |
| fermionic Keldysh indices | $k_i \in \{1, 2\}$ | $\alpha_i$ |
| bosonic (projected) Keldysh indices | $\kappa_i \in \{1, 2\}$ | $a_i, b_i \in \{q, \mathrm{cl}\}$ |
| bare three-point Keldysh vertex | $\gamma_0^\kappa$ | $\gamma^{q/\mathrm{cl}}$, $\tau^{1,0}/\sqrt{2}$ |
| normal-ordered equal-time propagator | $G_{\mathrm{n.o.}}(t, t)$ | $G(t, t^+)$ |
| Keldysh distribution function (fermionic) | $h(\nu)$ | $F(\nu)$, $1 - 2 f(\nu)$ |
| minus the $[1, 1]$ component of $G_0^{-1}$ | $\Delta_{\mathrm{eff}}^K$ | $\Delta^K$ (bath hybridization), $-[G_0^{-1}]^{11}$ |