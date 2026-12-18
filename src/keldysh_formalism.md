# Two-particle QFT in the real-frequency Keldysh formalism

Alternatively to the imaginary-time (Matsubara) formalism used on the other pages, two-particle quantum field theory can also be formulated in the real-frequency Keldysh formalism. This is particularly useful for studying non-equilibrium steady states, but can also be applied to equilibrium situations, avoiding the need for analytic continuation from imaginary to real frequencies.

:::{note}
Here, we will only discuss the Keldysh formalism in the steady state, which permits a Fourier transform from time to frequency space. In time-dependent situations, the two-particle quantities depend on more complicated time arguments (e.g., two-particle Green's functions depend on four time arguments), which makes the treatment more involved. We do not discuss this case here.
:::

:::{danger} To do
Introduce the Keldysh contour before going into specifics on the many-body action and correlation functions.
:::

## Many-body action in the Keldysh formalism

We begin again with the many-body Hamiltonian in second quantization. In the Keldysh formalism, the partition function is given by the path integral
\begin{align}
    Z &= \int \mathcal{D}[\bar{c}, c] \,e^{i S[\bar{c}, c]} \\
    S[\bar{c}, c] &= \int_\mathcal{C} dt \left\{ \sum_1 \bar{c}_1(t) i \partial_t c_1(t) - H[c_1^\dagger(t), c(t)] \right\} = S_0 + S_I \, ,
\end{align}
where the time integral runs along the Keldysh contour $\mathcal{C}$, which consists of a forward and backward branch running from $t=-\infty$ to $t=+\infty$ and back. The fields $\bar{c}_1(t)$ and $c_1(t)$ are defined on the contour, with the index $1$ again denoting all single-particle quantum numbers (e.g., momentum, spin, ...).

For an arbitrary quartic interaction, we can write the action as
\begin{align}
    S = S_0 + S_I = \overline{c}_1 (G_0^{-1})_{12} c_2 + \frac{1}{4} \overline{c}_1 \overline{c}_3 F_{0,1234} c_2 c_4 \, ,
\end{align}
where repeated indices imply summation/integration. Here, $G_0$ is the bare propagator and $F_0$ the bare four-point vertex, defined on the Keldysh contour.

## Correlation functions

The two-point and four-point correlation functions are defined as in the Matsubara formalism, with an additional contour-ordering operator $\mathcal{T}_\mathcal{C}$ and one factor of $i$,
\begin{align}
    G_{21} &= -i \langle \mathcal{T}_\mathcal{C} c_2 \overline{c}_1 \rangle \, , \\
    G^{(4)}_{4321} &= i \langle \mathcal{T}_\mathcal{C} c_4 c_2 \overline{c}_3 \overline{c}_1 \rangle \, .
\end{align}

:::{dropdown} Note on signs and prefactors
The factors of $i$ are motivated as follows. Correlation functions are most cleanly derived as functional derivatives of a generating functional with respect to source fields. The generating function in the Keldysh formalism reads
\begin{align}
    Z[\bar{J}, J] = \int \mathcal{D}[\bar{c}, c] \,e^{i S[\bar{c}, c] + i \bar{J} c + i \overline{c} J} \, .
\end{align}
Now, due to the factor of $i$ in the exponent, each functional derivative with respect to a source field brings down a factor of $i$, 
\begin{align}
    \frac{\delta}{\delta \bar{J}} &\leftrightarrow i c \, ; & \frac{\delta}{\delta J} &\leftrightarrow i \overline{c} \, .
\end{align}
Hence, a contour-ordered $2n$-point correlation function will contain a prefactor of $1/i^{(2n)}$,
\begin{align}
    \langle T_\mathcal{C} c_1 \ldots c_n \overline{c}_{n+1} \ldots \overline{c}_{2n} \rangle = \frac{1}{i^{2n}} \frac{1}{Z} \frac{\delta^{2n} Z}{\delta \bar{J}_1 \ldots \delta \bar{J}_n \delta J_{n+1} \ldots \delta J_{2n}} \Bigg|_{\bar{J}=J=0} \, .
\end{align}
Now, for an interacting theory, such computations cannot be done exactly. But we can do them for a non-interacting theory, for which we can compute the Gaussian path integral. The generating functional for the non-interacting theory reads
\begin{align}
    Z_0[\bar{J}, J] &= \int \mathcal{D}[\bar{c}, c] \,e^{i \bar{c} (G_0^{-1}) c + i \bar{J} c + i \overline{c} J} \\
    &= Z_0[0,0] \, e^{-i \bar{J} G_0 J} \, ,
\end{align}
where $Z_0[0,0]$ is the partition function of the non-interacting theory without sources. Taking functional derivatives, we find that each pair of fields contributes a factor of $-i G_0$ to the correlation function,
\begin{align}
    \frac{\delta^2 Z_0[\bar{J}, J]}{\delta \bar{J} \delta J} &= (-i) G_{0} Z_0 \, .
\end{align}
We hence find that the two-point correlation function is given by
\begin{align}
    \langle T_\mathcal{C} c \overline{c} \rangle_0 = \frac{1}{i^2} (-i) G_0 = i G_0 \ \Leftrightarrow \ G_0 = -i \langle T_\mathcal{C} c \overline{c} \rangle_0 \, .
\end{align}
By analogy, we demand the same normalization for the interacting theory.

For higher-point correlation functions, the situation is not so clear and indeed different conventions exist in the literature. Here, we follow the commonly used convention that an $n$-point correlation function contains a prefactor of $(-i)^{(n-1)}$.
:::

As a consequence, the tree expansion of the four-point correlation function reads
\begin{align}
    iG^{(4)}_{4321} = G_{41} G_{23} + \zeta G_{43} G_{21} + i G^{(4)}_{c,4321}\, ,
\end{align}
with the connected part given by
\begin{align}
    G^{(4)}_{c,4321} = - G_{4\tilde{1}} G_{2\tilde{3}} F_{\tilde{1}\tilde{2}\tilde{3}\tilde{4}} G_{\tilde{2}3} G_{\tilde{4}1}\, .
\end{align}

::::{dropdown} Note on signs and prefactors
For the disconnected terms, this form of the tree-expansion is motivated by the non-interacting case, where Wick's theorem gives
\begin{align}
    G^{(4)}_{0, 4321} &= i \langle T_\mathcal{C} c_4 c_2 \overline{c}_3 \overline{c}_1 \rangle_0 = i \left( \langle T_\mathcal{C} c_4 \bar{c}_1\rangle_0 \langle T_\mathcal{C} c_2 \bar{c}_3\rangle_0 + \zeta \langle T_\mathcal{C} c_4 \bar{c}_3\rangle_0 \langle T_\mathcal{C} c_2 \bar{c}_1\rangle_0 \right) \\
    &= i \left( i G_{0,41} i G_{0,23} + \zeta i G_{0,43} i G_{0,21} \right) = -i \left( G_{0,41} G_{0,23} + \zeta G_{0,43} G_{0,21} \right) \\ & \\
    \Leftrightarrow \quad i G^{(4)}_{0, 4321} &= G_{0,41} G_{0,23} + \zeta G_{0,43} G_{0,21} \, .
\end{align}

The sign of the connected part is best motivated by the first-order contribution in perturbation theory in the bare interaction $F_0$,
:::{image} diagrams/G4_PT.png
:::
::::

## Keldysh index structure of two- and four-point functions

Since a general $n$-point function is given via an expectation value of a product of $n$  fields, which can each be placed on either of the two branches of the Keldysh contour, it will have $2^n$ Keldysh components in total.

(keldysh-propagator)=
### Propagator

Starting, with the two-point Green's function, we can arrange its four Keldysh components in a $2\times 2$ matrix,
\begin{align}
    (G^{c_2 c_1}) = 
    \begin{pmatrix}
        G^{--} & G^{-+} \\
        G^{+-} & G^{++}
    \end{pmatrix} \, ,
\end{align}
where the superscripts $c_2, c_1 \in \{-, +\}$ denote whether the corresponding time argument is on the forward or backward branch of the contour, respectively. Explicitly, the components read
\begin{align}
    G^{-|+}(t_2, t_1) &= -i \langle \mathcal{T}_\mathcal{C} c^-(t_2) \overline{c}^+(t_1) \rangle = - \zeta i \langle \overline{c}(t_1) c(t_2) \rangle \equiv G^<(t_2, t_1) \\
    G^{+|-}(t_2, t_1) &= -i \langle \mathcal{T}_\mathcal{C} c^+(t_2) \overline{c}^-(t_1) \rangle = -i \langle c(t_2) \overline{c}(t_1) \rangle \equiv G^>(t_2, t_1) \\
    G^{--}(t_2, t_1) &= -i \langle \mathcal{T}_{\mathcal{C}} c^-(t_2) \overline{c}^-(t_1) \rangle = G^>(t_2, t_1) \theta(t_2 - t_1) + G^<(t_2, t_1) \theta(t_1 - t_2) \\
    G^{++}(t_2, t_1) &= -i \langle \mathcal{T}_{\mathcal{C}} c^+(t_2) \overline{c}^+(t_1) \rangle = G^<(t_2, t_1) \theta(t_2 - t_1) + G^>(t_2, t_1) \theta(t_1 - t_2) \, ,
\end{align}
where we have suppressed all other dependencies for ease of notation. Here, the contour-time-ordering has been made explicit and the *greater* and *lesser* Green's functions $G^>$ and $G^<$ have been introduced.

As can be confirmed by direct calculation, the four Keldysh components are not independent, but satisfy the relation
\begin{align}
    G^{-|+} + G^{+|-} = G^{--} + G^{++} \, .
\end{align}

:::{dropdown} Explicit calculation (for $t_2 \neq t_1$)
Adding the contour-ordered expressions for $G^{--}$ and $G^{++}$ directly gives
\begin{align}
    G^{--}(t_2, t_1) + G^{++}(t_2, t_1)
    &= \left[ G^>(t_2, t_1) + G^<(t_2, t_1) \right] \left[ \theta(t_2 - t_1) + \theta(t_1 - t_2) \right] \\
    &= G^>(t_2, t_1) + G^<(t_2, t_1)
    = G^{+|-}(t_2, t_1) + G^{-|+}(t_2, t_1) \, ,
\end{align}
using $\theta(t_2 - t_1) + \theta(t_1 - t_2) = 1$ for $t_2 \neq t_1$. $\checkmark$
:::

As discussed in the [equal-time limit](#keldysh-equal-time) below, this identity has an important caveat at $t_2 = t_1$ whenever contour ordering is fixed by normal ordering of an equal-time operator product.

Making use of this redundancy motivates the *Keldysh rotation*, defined as
\begin{align}
    G^{k_2 k_1} = D^{k_2 c_2} G^{c_2 c_1} (D^{-1})^{c_1 k_1} \, ,
\end{align}
with the transformation matrix
\begin{align}
    D &= \frac{1}{\sqrt{2}}
    \begin{pmatrix}
        1 & -1 \\
        1 & 1
    \end{pmatrix}\, ; &
    D^{-1} &= \frac{1}{\sqrt{2}}
    \begin{pmatrix}
        1 & 1 \\
        -1 & 1
    \end{pmatrix} \, .
\end{align}
The Keldysh-rotated Green's function then takes the form
\begin{align}
    (G^{k_2 k_1}) =
    \begin{pmatrix}
        0 & G^A \\
        G^R & G^K
    \end{pmatrix} \, ,
\end{align}
where the component $G^{11}$ vanishes by construction. $G^R(t_2, t_1) = -i \langle [c(t_2), \overline{c}(t_1)]_\zeta \rangle \theta(t_2 - t_1)$ is the physically relevant *retarded Green's function*, $G^A(t_2, t_1) = [G^R(t_1, t_2)]^*$ is the *advanced* component, and $G^K(t_2, t_1) = G^>(t_2, t_1) + G^<(t_2, t_1) = -[G^K(t_1, t_2)]^*$ is the *Keldysh* component. With the Fourier transform of the section on [frequency parametrizations](frequency_parametrizations.md), $G^R(\nu)$ is therefore analytic in the upper half of the complex $\nu$ plane, while $G^A(\nu) = [G^R(\nu)]^*$ (for real $\nu$) is analytic in the lower half.

(keldysh-equal-time)=
#### Equal-time limit ($t_1 = t_2$) and occupation in Keldysh space

At equal times $t_2 = t_1 \equiv t$, the contour-ordered propagators $G^{--}(t, t)$ and $G^{++}(t, t)$ are discontinuous across $t_2 - t_1 = 0$ and must be assigned a point-splitting prescription. Two distinct prescriptions arise:

1. **Normal ordering (operator expectation values and interaction vertices).** In a normal-ordered Hamiltonian, every creation field $\overline{c}(t)$ acts *later* along the contour than the annihilation field $c(t)$ at the same physical time $t$. On the forward branch ($-$), which runs toward increasing $t$, this means $t_1 = t^+ \equiv t + 0^+$; on the backward branch ($+$), which runs toward *decreasing* $t$, this means $t_1 = t^- \equiv t - 0^+$. Consequently, on *both* branches the equal-time normal-ordered propagator equals the lesser function:
   \begin{align}
       G^{--}_{o_2 o_1}(t, t^+) = G^{++}_{o_2 o_1}(t, t^-) = G^{<}_{o_2 o_1}(t, t) = -\zeta i \langle \overline{c}_{o_1}(t)\, c_{o_2}(t) \rangle \equiv -\zeta i\, n_{o_2 o_1} \, ,
   \end{align}
   where $n_{o_2 o_1} = \langle \overline{c}_{o_1}(t)\, c_{o_2}(t) \rangle$ is the single-particle density matrix (for fermions, $\zeta = -1$, $G^<_{o_2 o_1}(t, t) = i\, n_{o_2 o_1}$, and the diagonal entry $n_{oo} = n_o \in [0, 1]$ is the occupation per spin of orbital $o$). Using the canonical (anti)commutation relation $[c_{o_2}(t), \overline{c}_{o_1}(t)]_\zeta = \delta_{o_2 o_1}$, the greater function is
   \begin{align}
       G^{>}_{o_2 o_1}(t, t) = -i \langle c_{o_2}(t)\, \overline{c}_{o_1}(t) \rangle = -i\left(\delta_{o_2 o_1} + \zeta\, n_{o_2 o_1}\right) \, ,
   \end{align}
   so the redundancy $G^{--} + G^{++} = G^{-+} + G^{+-}$ **fails** under normal ordering by the canonical equal-time jump:
   \begin{align}
       \left(G^{-|+}_{o_2 o_1}(t, t) + G^{+|-}_{o_2 o_1}(t, t)\right) - \left(G^{--}_{o_2 o_1}(t, t^+) + G^{++}_{o_2 o_1}(t, t^-)\right) = G^>_{o_2 o_1}(t, t) - G^<_{o_2 o_1}(t, t) = -i\,\delta_{o_2 o_1} \, .
   \end{align}
   Applying the Keldysh rotation $D G_{\mathrm{n.o.}}(t, t) D^{-1}$ to the normal-ordered equal-time matrix $\bigl(\begin{smallmatrix} G^< & G^< \\ G^> & G^< \end{smallmatrix}\bigr)$ gives a *nonzero* $[1, 1]$ entry:
   \begin{align}
       \left(G_{\mathrm{n.o.}, o_2 o_1}^{k_2 k_1}(t, t)\right)
       &= D \begin{pmatrix} G^<_{o_2 o_1}(t, t) & G^<_{o_2 o_1}(t, t) \\ G^>_{o_2 o_1}(t, t) & G^<_{o_2 o_1}(t, t) \end{pmatrix} D^{-1}
       = \begin{pmatrix}
           \frac{1}{2}\big(G^<_{o_2 o_1}(t, t) - G^>_{o_2 o_1}(t, t)\big) & \frac{1}{2}\big(G^<_{o_2 o_1}(t, t) - G^>_{o_2 o_1}(t, t)\big) \\
           \frac{1}{2}\big(G^>_{o_2 o_1}(t, t) - G^<_{o_2 o_1}(t, t)\big) & \frac{1}{2}\big(G^>_{o_2 o_1}(t, t) + 3 G^<_{o_2 o_1}(t, t)\big)
       \end{pmatrix} \\
       &= \begin{pmatrix}
           +\frac{i}{2}\delta_{o_2 o_1} & +\frac{i}{2}\delta_{o_2 o_1} \\
           -\frac{i}{2}\delta_{o_2 o_1} & G^K_{o_2 o_1}(t, t) + \frac{i}{2}\delta_{o_2 o_1}
       \end{pmatrix} \, .
   \end{align}
   Notice in particular that $G_{\mathrm{n.o.}, o_2 o_1}^{11}(t, t) + G_{\mathrm{n.o.}, o_2 o_1}^{22}(t, t) = G^K_{o_2 o_1}(t, t) + i\,\delta_{o_2 o_1} = 2 G^<_{o_2 o_1}(t, t)$, whereas $G_{\mathrm{n.o.}, o_2 o_1}^{12}(t, t) + G_{\mathrm{n.o.}, o_2 o_1}^{21}(t, t) = 0$.

2. **Symmetric midpoint (unregularized Fourier inversion).** Inverting the frequency-space Green's functions at $t_2 - t_1 = 0$ without an $e^{\pm i\nu 0^+}$ convergence factor (understood as the symmetric frequency limit $\lim_{\nu_{\max}\to\infty}\int_{-\nu_{\max}}^{\nu_{\max}} \frac{d\nu}{2\pi}$ for the $1/\nu$ tails of $G^R$ and $G^A$) evaluates step functions at their midpoint $\theta(0) = \frac{1}{2}$. In that symmetric prescription $G^{11}(t, t) = 0$ is restored, while
   \begin{align}
       \int \frac{d\nu}{2\pi}\, G^R_{o_2 o_1}(\nu) &= -\frac{i}{2}\delta_{o_2 o_1} \, , &
       \int \frac{d\nu}{2\pi}\, G^A_{o_2 o_1}(\nu) &= +\frac{i}{2}\delta_{o_2 o_1} \, , \\
       \int \frac{d\nu}{2\pi}\, \left(G^R_{o_2 o_1}(\nu) + G^A_{o_2 o_1}(\nu)\right) &= 0 \, , &
       \int \frac{d\nu}{2\pi}\, \left(G^R_{o_2 o_1}(\nu) - G^A_{o_2 o_1}(\nu)\right) &= -i\,\delta_{o_2 o_1} \, .
   \end{align}
   For the Keldysh component, which is continuous at $t_2 = t_1$, the midpoint and normal-ordered values coincide:
   \begin{align}
       G^K_{o_2 o_1}(t, t) = \int \frac{d\nu}{2\pi}\, G^K_{o_2 o_1}(\nu) = G^>_{o_2 o_1}(t, t) + G^<_{o_2 o_1}(t, t) = -i\left(\delta_{o_2 o_1} + 2\zeta\, n_{o_2 o_1}\right) \, .
   \end{align}
   For fermions ($\zeta = -1$), $G^K_{o_2 o_1}(t, t) = i(2 n_{o_2 o_1} - \delta_{o_2 o_1})$, which vanishes at half filling ($n = \frac{1}{2}$) and measures only the deviation from half filling.

Expressing $G^< = \frac{1}{2}\big[G^K - (G^R - G^A)\big]$ in frequency space turns these two identities into the exact **Keldysh occupation identity** for fermions ($\zeta = -1$), valid in *any* steady state (in or out of thermal equilibrium, with or without particle-hole symmetry):
\begin{align}
    \boxed{\ n_{o_2 o_1} = \int_{-\infty}^{\infty} \frac{d\nu}{2\pi} \left(-i\, G^<_{o_2 o_1}(\nu)\right) = \frac{1}{2}\,\delta_{o_2 o_1} + \frac{1}{2} \int_{-\infty}^{\infty} \frac{d\nu}{2\pi} \left(-i\, G^K_{o_2 o_1}(\nu)\right) \ } \, .
\end{align}

:::{dropdown} Explicit calculation
From $G^K = G^> + G^<$ and $G^R - G^A = G^> - G^<$, we have $G^<(\nu) = \frac{1}{2}\big[G^K(\nu) - (G^R(\nu) - G^A(\nu))\big]$. Integrating over all real frequencies and using the spectral sum rule $\int_{-\infty}^{\infty} \frac{d\nu}{2\pi}\, i\big(G^R_{o_2 o_1}(\nu) - G^A_{o_2 o_1}(\nu)\big) = \langle \{c_{o_2}, \overline{c}_{o_1}\} \rangle = \delta_{o_2 o_1}$ yields
\begin{align}
    n_{o_2 o_1}
    &= \int_{-\infty}^{\infty} \frac{d\nu}{2\pi} \left(-i\, G^<_{o_2 o_1}(\nu)\right) \\
    &= \frac{1}{2} \int_{-\infty}^{\infty} \frac{d\nu}{2\pi} \left(-i\, G^K_{o_2 o_1}(\nu)\right)
     + \frac{1}{2} \underbrace{\int_{-\infty}^{\infty} \frac{d\nu}{2\pi}\, i\left(G^R_{o_2 o_1}(\nu) - G^A_{o_2 o_1}(\nu)\right)}_{=\, \delta_{o_2 o_1}} \\
    &= \frac{1}{2}\,\delta_{o_2 o_1} + \frac{1}{2} \int_{-\infty}^{\infty} \frac{d\nu}{2\pi} \left(-i\, G^K_{o_2 o_1}(\nu)\right) \, . \ \checkmark
\end{align}
For general statistics $\zeta = \pm 1$, with the Keldysh loop measure $\int_\nu = \zeta i \int \frac{d\nu}{2\pi}$, the same algebra yields $n_{o_2 o_1} = \int_\nu G^<_{o_2 o_1}(\nu) = -\frac{\zeta}{2}\,\delta_{o_2 o_1} + \frac{1}{2}\int_\nu G^K_{o_2 o_1}(\nu)$. For a $d$-dimensional lattice model with momentum-resolved propagator $G(\nu, \mathbf{k})$, an additional Brillouin-zone average $\int_{\mathrm{BZ}} \frac{d^d k}{(2\pi)^d}$ acts on both sides and leaves the $-\frac{\zeta}{2}\,\delta_{o_2 o_1}$ (i.e. $\frac{1}{2}\,\delta_{o_2 o_1}$ for fermions) term unchanged.
:::

:::{important} Why the $\frac{1}{2}\delta_{o_2 o_1}$ form is exact and improves high-frequency convergence
The constant $\frac{1}{2}\delta_{o_2 o_1}$ is *not* a particle-hole-symmetry assumption: it is the exact equal-time normal-ordering jump contributed by $-\frac{1}{2}(G^R - G^A)$, fixed identically by $\{c_{o_2}, \overline{c}_{o_1}\} = \delta_{o_2 o_1}$. Passing from $-i G^<$ to $\frac{1}{2}\delta + \frac{1}{2}(-i G^K)$ also removes the slow $\mathcal{O}(1/\nu^2)$ spectral tail from the negative-frequency half-axis: in the presence of a constant broadening $\eta > 0$ (such as wide-band hybridization or a regularizer), $G^R(\nu) - G^A(\nu) \sim -2i\eta/\nu^2$ is even at large $|\nu|$ while the Keldysh distribution function $h(\nu) \to \pm 1$ as $\nu \to \pm\infty$ (e.g. $h(\nu) = \tanh(\nu / 2T)$ in thermal equilibrium) is odd, so the leading $\mathcal{O}(1/\nu^2)$ parts of $G^K(\nu) \sim h(\nu)\big(G^R(\nu) - G^A(\nu)\big)$ cancel between $\nu \to +\infty$ and $\nu \to -\infty$ on a symmetric frequency window $[-\nu_{\max}, \nu_{\max}]$, improving the finite-window truncation error from $\mathcal{O}(1/\nu_{\max})$ (for $-i G^<$) to $\mathcal{O}(1/\nu_{\max}^2)$ (for $\frac{1}{2} + \frac{1}{2}\int(-i G^K)$). For off-diagonal elements $o_1 \neq o_2$, $\{c_{o_2}, \overline{c}_{o_1}\} = 0$, so the $\frac{1}{2}$ term vanishes.
:::

### Bubble

This Keldysh structure of the propagator carries over to the [bubble](two-particle-channels#bare-and-dressed-bubbles), following directly from its definition as a product of two propagators. In Keldysh space, the bubble reads
\begin{align}
    \chi_0^{k_4, k_3, k_2, k_1} = G^{k_4 k_1} G^{k_2 k_3} \, .
\end{align}

Formally organizing the $16$ Keldysh components in a $4\times 4$ matrix, we find the explicit structure
\begin{align}
    (\chi_0^{k_4 k_3 k_2 k_1}) &=
    \begin{pmatrix}
        1111 & 1112 & 1121 & 1122 \\
        1211 & 1212 & 1221 & 1222 \\
        2111 & 2112 & 2121 & 2122 \\
        2211 & 2212 & 2221 & 2222
    \end{pmatrix} \\
    &= 
    \begin{pmatrix}
        G^{11} G^{11} & G^{12} G^{11} & G^{11} G^{21} & G^{12} G^{21} \\
        G^{11} G^{12} & G^{12} G^{12} & G^{11} G^{22} & G^{12} G^{22} \\
        G^{21} G^{11} & G^{22} G^{11} & G^{21} G^{21} & G^{22} G^{21} \\
        G^{21} G^{12} & G^{22} G^{12} & G^{21} G^{22} & G^{22} G^{22}
    \end{pmatrix} \\
    &=
    \begin{pmatrix}
        0 & 0 & 0 & G^A G^R \\
        0 & G^A G^A & 0 & G^A G^K \\
        0 & 0 & G^R G^R & G^K G^R \\
        G^R G^A & G^K G^A & G^R G^K & G^K G^K
    \end{pmatrix}\, .
\end{align}


### Self-energy

The Keldysh rotation can be applied to the self-energy, $\Sigma^{k_1 k_2} = D^{k_1 c_1} \Sigma^{c_1 c_2} (D^{-1})^{c_2 k_2}$, leading to the following Keldysh structure,
\begin{align}
    (\Sigma^{k_1 k_2}) =
    \begin{pmatrix}
        \Sigma^{K} & \Sigma^{R} \\
        \Sigma^{A} & 0
    \end{pmatrix} \, .
\end{align} 
Due to causality, the component $\Sigma^{22}$ vanishes identically. Note that, compared to $G$, the Keldysh indices $k_1$ and $k_2$ of the self-energy are interchanged.

:::{dropdown} Reason why
This fact can be most easily motivated by looking at the Dyson equation in the form $G^{-1} = G_0^{-1} - \Sigma$. Since the inverse of the $2\times 2$ Keldysh matrix satisfies
\begin{align}
\begin{pmatrix}
    0 & A \\
    R & K
\end{pmatrix}^{-1} =
\begin{pmatrix}
    -R^{-1} K A^{-1} & R^{-1} \\
    A^{-1} & 0
\end{pmatrix} \, ,
\end{align}
as verified directly by block multiplication (holding for non-commuting orbital matrices as well as scalars), the positions of the retarded and advanced components are swapped, and the other non-trivial component is the $[1, 1]$ component. It follows that the self-energy must have the same structure.
:::

(keldysh-hartree)=
#### The Hartree self-energy in Keldysh space

For a local, instantaneous, SU(2)-symmetric Hubbard interaction $H_I = U \sum_o n_{o\uparrow} n_{o\downarrow}$ (fermions, $\zeta = -1$, $F_{0,d} = -U$), the first-order (Hartree) term of the [Schwinger-Dyson equation](parquet_theory.md#schwinger-dyson-equation), $\Sigma_{\mathrm{H}} = \zeta F_0 \cdot G$ (whose spin sum $[F_0 \cdot G] \to F_{0,d}$ projects onto the density component, see the [spin projection of the loop products](gw_approximation.md#spin-projection-of-the-loop-products)), closes an instantaneous bare vertex onto an equal-time propagator. On the Keldysh contour, normal ordering of $H_I$ selects $G^{--}_{oo}(t, t^+) = G^{++}_{oo}(t, t^-) = G^<_{oo}(t, t) = i\, n_o$ on each branch (see the [equal-time limit](#keldysh-equal-time) above), while the contour bare vertex $F_{0,d}^{c_1 c_4 c_3 c_2} = (-c_1)\delta_{c_1 = c_2 = c_3 = c_4} F_{0,d}$ is diagonal in branch space with opposite signs on the forward ($-$) and backward ($+$) branches. With the Keldysh loop factor $\zeta i = -i$ (so that $\zeta i\, G^<_{oo}(t, t) = n_o$), the contour-basis Hartree self-energy is purely branch-diagonal and static:
\begin{align}
    [\Sigma_{\mathrm{H}}^{c_1 c_2}]_{o_1 o_2} = (-c_1)\,\delta_{c_1 c_2}\, \delta_{o_1 o_2}\, U n_{o_1}
    \quad \Longleftrightarrow \quad
    \left(\Sigma_{\mathrm{H}}^{c_1 c_2}\right)_{o_1 o_2} = \delta_{o_1 o_2}\, U n_{o_1}
    \begin{pmatrix}
        1 & 0 \\
        0 & -1
    \end{pmatrix} \, .
\end{align}
Applying the Keldysh rotation $\Sigma_{\mathrm{H}}^{k_1 k_2} = D^{k_1 c_1} \Sigma_{\mathrm{H}}^{c_1 c_2} (D^{-1})^{c_2 k_2}$ (using $D \operatorname{diag}(1, -1) D^{-1} = \bigl(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\bigr)$, as for $F_0^{\kappa_1 \kappa_2}$ [below](#bare-three-point-keldysh-vertex)) gives
\begin{align}
    \boxed{\ \left(\Sigma_{\mathrm{H}}^{k_1 k_2}\right)_{o_1 o_2}
    = \delta_{o_1 o_2}\, U n_{o_1}
    \begin{pmatrix}
        0 & 1 \\
        1 & 0
    \end{pmatrix}
    \quad \Longleftrightarrow \quad
    \Sigma_{\mathrm{H}}^R = \Sigma_{\mathrm{H}}^A = \operatorname{diag}(U n_o)\, , \qquad
    \Sigma_{\mathrm{H}}^K = \Sigma_{\mathrm{H}}^{22} = 0 \ } \, .
\end{align}
The Hartree self-energy is real, Hermitian, independent of frequency and momentum, and has a **vanishing Keldysh component** both in and out of thermal equilibrium.

:::{warning} The equal-time Schwinger-Dyson trap in rotated Keldysh space
Evaluating the Hartree term $\Sigma_{\mathrm{H}}^{k_1 k_2} = \zeta \sum_{k_3, k_4} F_{0,d}^{k_1 k_4 k_3 k_2} \int_\nu G^{k_4 k_3}(\nu)$ (suppressing the diagonal orbital index $o$) *naively* in the Keldysh-rotated frequency basis (setting $G^{11}(\nu) = 0$ and integrating without the equal-time normal-ordering prescription) yields the **wrong** Hartree shift $U(n - \frac{1}{2})$ instead of $U n$!

Explicitly, with $\zeta F_{0,d}^{k_1 k_4 k_3 k_2} = +\frac{U}{2}$ for odd $k_1 + k_2 + k_3 + k_4$ (and $0$ otherwise) and $\int_\nu = \zeta i \int \frac{d\nu}{2\pi} = \int \frac{d\nu}{2\pi i}$:
- For $\Sigma_{\mathrm{H}}^{12} = \Sigma_{\mathrm{H}}^R$ and $\Sigma_{\mathrm{H}}^{21} = \Sigma_{\mathrm{H}}^A$ ($k_1 + k_2$ odd, selecting even $k_3 + k_4$):
  \begin{align}
      \Sigma_{\mathrm{H},\mathrm{naive}}^{R/A} = \frac{U}{2} \int \frac{d\nu}{2\pi i} \left( \underbrace{G^{11}(\nu)}_{=\, 0} + G^K(\nu) \right) = \frac{U}{2} \int \frac{d\nu}{2\pi} \left(-i\, G^K(\nu)\right) = U \left( n - \frac{1}{2} \right) \, .
  \end{align}
- For $\Sigma_{\mathrm{H}}^{11} = \Sigma_{\mathrm{H}}^K$ and $\Sigma_{\mathrm{H}}^{22}$ ($k_1 + k_2$ even, selecting odd $k_3 + k_4$):
  \begin{align}
      \Sigma_{\mathrm{H}}^{K} = \Sigma_{\mathrm{H}}^{22} = \frac{U}{2} \int \frac{d\nu}{2\pi i} \left( G^R(\nu) + G^A(\nu) \right) = \frac{U}{2}(-i)\left(-\frac{i}{2} + \frac{i}{2}\right) = 0 \, .
  \end{align}

Restoring the normal-ordered equal-time matrix $G_{\mathrm{n.o.}}(t, t)$ from the [equal-time section](#keldysh-equal-time) replaces $G^{11} + G^{22} = G^K(t, t)$ by $G_{\mathrm{n.o.}}^{11}(t, t) + G_{\mathrm{n.o.}}^{22}(t, t) = G^K(t, t) + i = 2 G^<(t, t) = 2i n$, restoring the exact $\Sigma_{\mathrm{H}}^{R/A} = U n$ while keeping $G_{\mathrm{n.o.}}^{12}(t, t) + G_{\mathrm{n.o.}}^{21}(t, t) = 0 \implies \Sigma_{\mathrm{H}}^K = \Sigma_{\mathrm{H}}^{22} = 0$.

Physically, the midpoint ($\theta(0) = \frac{1}{2}$) prescription corresponds to the Weyl-ordered interaction $U(n_\uparrow - \frac{1}{2})(n_\downarrow - \frac{1}{2}) = U n_\uparrow n_\downarrow - \frac{U}{2}(n_\uparrow + n_\downarrow) + \frac{U}{4}$ rather than the normal-ordered interaction $U n_\uparrow n_\downarrow$: relative to $H_I = U n_\uparrow n_\downarrow$, it shifts the Hartree self-energy (and hence the effective chemical potential) by $-\frac{U}{2}$ at every filling. This error is easy to overlook at half filling ($n = \frac{1}{2}$) if one has already absorbed $\mu = U/2$ into the bare propagator so that the remaining Hartree shift vanishes, $U(n - \frac{1}{2}) = 0$, whereas working with $H_I = U n_\uparrow n_\downarrow$ and an unshifted bare propagator requires the full $\Sigma_{\mathrm{H}}^{R/A} = U n$. The same conclusion follows in the [bosonic Keldysh basis](#bare-three-point-keldysh-vertex), where $\Sigma_{\mathrm{H}} = \zeta \sum_{\kappa_1, \kappa_2} \gamma_0^{\kappa_1} F_{0,d}^{\kappa_1 \kappa_2} \operatorname{tr}\!\big(\gamma_0^{\kappa_2}\, \zeta i\, G_{\mathrm{n.o.}}(t, t)\big)$ pairs $\gamma_0^2 = \mathbb{1}/\sqrt{2}$ with $\operatorname{tr}(\zeta i G_{\mathrm{n.o.}}) = 2n$ (vs. $\operatorname{tr}(\zeta i G_{\mathrm{midpoint}}) = 2n - 1$) and $\gamma_0^1 = \sigma_x/\sqrt{2}$ with $G_{\mathrm{n.o.}}^{12} + G_{\mathrm{n.o.}}^{21} = 0$.
:::

(dyson-equation)=
### Dyson equation

Speaking of the Dyson equation, which reads in its most general form
\begin{align}
    G = G_0 + G_0 \circ \Sigma \circ G \, ,
\end{align}
where the connector $\circ$ denotes contractions in time and single-particle quantum numbers. Making the Keldysh structure explicit, separate Dyson equations for the individual Keldysh components can be derived. They read
\begin{align}
    G^{R} &= G_0^{R} + G_0^{R} \bullet \Sigma^{R} \bullet G^{R} \, , \\
    G^{A} &= G_0^{A} + G_0^{A} \bullet \Sigma^{A} \bullet G^{A} \, , \\
    G^{K} &= (1 + G^{R} \bullet \Sigma^{R}) \bullet G_0^{K} \bullet (1 + \Sigma^{A} \bullet G^{A}) + G^{R} \bullet \Sigma^{K} \bullet G^{A} \, ,
\end{align}
where the bullet $\bullet$ denotes contractions over all indices and variables except the Keldysh indices.


:::{dropdown} Explicit derivation
To derive these equations, we start from the general Dyson equation written explicitly in Keldysh space,
\begin{align}
    \begin{pmatrix}
        0 & G^{A} \\
        G^{R} & G^{K}
    \end{pmatrix} &=
    \begin{pmatrix}
        0 & G_0^{A} \\
        G_0^{R} & G_0^{K}
    \end{pmatrix} +
    \begin{pmatrix}
        0 & G_0^{A} \\
        G_0^{R} & G_0^{K}
    \end{pmatrix} \bullet
    \begin{pmatrix}
        \Sigma^{K} & \Sigma^{R} \\
        \Sigma^{A} & 0
    \end{pmatrix} \bullet
    \begin{pmatrix}
        0 & G^{A} \\
        G^{R} & G^{K}
    \end{pmatrix} \\
    &= \begin{pmatrix}
        0 & G_0^{A} \\
        G_0^{R} & G_0^{K}
    \end{pmatrix} + 
    \begin{pmatrix}
        0 & G_0^{A} \bullet \Sigma^{A} \bullet G^{A} \\
        G_0^{R} \bullet \Sigma^{R} \bullet G^{R} & (G_0^{R} \bullet \Sigma^{K} + G_0^{K} \bullet \Sigma^{A})  \bullet G^{A} + G_0^{R} \bullet \Sigma^{R} \bullet G^{K}
    \end{pmatrix} \, .
\end{align}
We directly obtain the two independent Dyson equations for the retarded and advanced components,
\begin{align}
    G^{R} &= G_0^{R} + G_0^{R} \bullet \Sigma^{R} \bullet G^{R} \, , \\
    G^{A} &= G_0^{A} + G_0^{A} \bullet \Sigma^{A} \bullet G^{A} \, ,
\end{align}
as well as the equation for the Keldysh component,
\begin{align}
    G^{K} &= G_0^{K} + G_0^{R} \bullet \Sigma^{K} \bullet G^{A} + G_0^{K} \bullet \Sigma^{A} \bullet G^{A} + G_0^{R} \bullet \Sigma^{R} \bullet G^{K} \, .
\end{align}
To solve the last equation for $G^K$, we first rewrite it as
\begin{align}
    (1 - G_0^{R} \bullet \Sigma^{R}) \bullet G^{K} &= G_0^{K} \bullet (1 + \Sigma^{A} \bullet G^{A}) + G_0^{R} \bullet \Sigma^{K} \bullet G^{A} \, .
\end{align}
Next, we observe that we can utilize the Dyson equation for $G^R$ (twice) to write
\begin{align}
    (1 - G_0^{R} \bullet \Sigma^{R})^{-1} &= G^R \bullet (G^{R})^{-1} (1 - G_0^{R} \bullet \Sigma^{R})^{-1} \\
    &= G^R \bullet (G^R - G_0^R \bullet \Sigma^R \bullet G^R)^{-1} \\
    &= \boxed{G^R \bullet (G_0^R)^{-1}} \\
    &= G^R \bullet [(G^R)^{-1} + \Sigma^R] = \boxed{1 + G^R \bullet \Sigma^R} \, .
\end{align}
Hence, we obtain for the Keldysh component
\begin{align}
    G^{K} &= \underbrace{(1 - G_0^{R} \bullet \Sigma^{R})^{-1}}_{= 1 + G^R \bullet \Sigma^R} \bullet G_0^{K} \bullet (1 + \Sigma^{A} \bullet G^{A}) + \underbrace{(1 - G_0^{R} \bullet \Sigma^{R})^{-1}}_{= G^R \bullet (G_0^R)^{-1}} \bullet G_0^{R} \bullet \Sigma^{K} \bullet G^{A} \\
    &= (1 + G^{R} \bullet \Sigma^{R}) \bullet G_0^{K} \bullet (1 + \Sigma^{A} \bullet G^{A}) + G^{R} \bullet \Sigma^{K} \bullet G^{A} \, . \ \checkmark 
\end{align}
:::

In practice, one will calculate all Keldysh components of $\Sigma$, evaluate the Dyson equations for the retarded and advanced components first (usually in the more practical form $(G^{R/A})^{-1} = (G_0^{R/A})^{-1} - \Sigma^{R/A}$, and finally evaluate the third equation to obtain $G^K$.

:::{note}
Often, the Keldysh component of the bare propagator is zero, $G_0^K = 0$, which is, e.g., the case for the Hubbard model (strictly speaking, it is a purely regularizing term $\sim i0^+$, which can be omitted in the presence of a Keldysh component of the self-energy). In this case, the Dyson equation for the Keldysh component simplifies to
\begin{align}
    G^{K} = G^{R} \bullet \Sigma^{K} \bullet G^{A} \, .
\end{align}
:::

(dyson-hartree-invariance)=
#### Absorbing a static Hermitian self-energy into $G_{0,\mathrm{H}}$

Because the Hartree self-energy $\Sigma_{\mathrm{H}}$ is static, Hermitian ($(\Sigma_{\mathrm{H}}^R)^\dagger = \Sigma_{\mathrm{H}}^R = \Sigma_{\mathrm{H}}^A$), and has $\Sigma_{\mathrm{H}}^K = \Sigma_{\mathrm{H}}^{22} = 0$, it is exact and numerically advantageous to split the total self-energy into its static and decaying dynamic parts,
\begin{align}
    \Sigma_{\mathrm{tot}}(\nu) = \Sigma_{\mathrm{H}} + \Sigma_{\mathrm{dyn}}(\nu) \, , \qquad \Sigma_{\mathrm{dyn}}(\nu) = \mathcal{O}(1/\nu) \quad \text{as } |\nu| \to \infty \, ,
\end{align}
and absorb $\Sigma_{\mathrm{H}}$ into a **Hartree-shifted bare propagator** $G_{0,\mathrm{H}}$, defined in $2\times 2$ Keldysh matrix form by
\begin{align}
    G_{0,\mathrm{H}}^{-1} \equiv G_0^{-1} - \Sigma_{\mathrm{H}} \, .
\end{align}
Explicitly, its components read
\begin{align}
    \left(G_{0,\mathrm{H}}^R\right)^{-1} &= \left(G_0^R\right)^{-1} - \Sigma_{\mathrm{H}}^R \, , &
    G_{0,\mathrm{H}}^A &= \left(G_{0,\mathrm{H}}^R\right)^\dagger \, , &
    G_{0,\mathrm{H}}^K &= G_{0,\mathrm{H}}^R \bullet \Delta_{\mathrm{eff}}^K \bullet G_{0,\mathrm{H}}^A \, ,
\end{align}
where $\Delta_{\mathrm{eff}}^K \equiv (G_0^R)^{-1} \bullet G_0^K \bullet (G_0^A)^{-1} = -[G_0^{-1}]^{11}$ is minus the $[1, 1]$ component of $G_0^{-1}$ (matching the sign of $\Sigma^K$ in $G^{-1} = G_0^{-1} - \Sigma$; for instance, the bath hybridization $\Delta^K$ in an impurity model, not to be confused with the $U$-reducible SBE vertex $\Delta^r$ on the [SBE page](single_boson_exchange.md#sbe-decomposition), or the equilibrium broadening $-2i\eta \tanh(\nu / 2T)$ for an isolated lattice with regulator $\eta > 0$).

**Exact Dyson invariance:** Solving the Keldysh Dyson equation with $(G_{0,\mathrm{H}}, \Sigma_{\mathrm{dyn}})$ yields the **exact same** $(G^R, G^A, G^K)$ as solving with $(G_0, \Sigma_{\mathrm{H}} + \Sigma_{\mathrm{dyn}})$, for arbitrary multi-orbital matrix propagators and arbitrary non-equilibrium steady states:
\begin{align}
    G^R &= \left[(G_{0,\mathrm{H}}^R)^{-1} - \Sigma_{\mathrm{dyn}}^R\right]^{-1} \, , &
    G^A &= \left[(G_{0,\mathrm{H}}^A)^{-1} - \Sigma_{\mathrm{dyn}}^A\right]^{-1} \, , \\
    G^K &= \left(1 + G^R \bullet \Sigma_{\mathrm{dyn}}^R\right) \bullet G_{0,\mathrm{H}}^K \bullet \left(1 + \Sigma_{\mathrm{dyn}}^A \bullet G^A\right) + G^R \bullet \Sigma_{\mathrm{dyn}}^K \bullet G^A \, .
\end{align}

:::{dropdown} Explicit calculation
Because $\Sigma_{\mathrm{H}}^K = \Sigma_{\mathrm{H}}^{22} = 0$ and $\Sigma_{\mathrm{H}}^R = \Sigma_{\mathrm{H}}^A = (\Sigma_{\mathrm{H}}^R)^\dagger$, subtracting $\Sigma_{\mathrm{H}}$ from $G_0^{-1}$ leaves the $[1, 1]$ inverse block unchanged:
\begin{align}
    \left[G_{0,\mathrm{H}}^{-1}\right]^{11}
    = -\left(G_{0,\mathrm{H}}^R\right)^{-1} \bullet G_{0,\mathrm{H}}^K \bullet \left(G_{0,\mathrm{H}}^A\right)^{-1}
    = \left[G_0^{-1}\right]^{11}
    = -\Delta_{\mathrm{eff}}^K \, ,
\end{align}
which gives $G_{0,\mathrm{H}}^K = G_{0,\mathrm{H}}^R \bullet \Delta_{\mathrm{eff}}^K \bullet G_{0,\mathrm{H}}^A$. Inserting the identities $1 + G^R \bullet \Sigma_{\mathrm{dyn}}^R = G^R \bullet (G_{0,\mathrm{H}}^R)^{-1}$ and $1 + \Sigma_{\mathrm{dyn}}^A \bullet G^A = (G_{0,\mathrm{H}}^A)^{-1} \bullet G^A$ from the [derivation above](#dyson-equation) (and preserving matrix multiplication order throughout) yields
\begin{align}
    \left(1 + G^R \bullet \Sigma_{\mathrm{dyn}}^R\right) \bullet G_{0,\mathrm{H}}^K \bullet \left(1 + \Sigma_{\mathrm{dyn}}^A \bullet G^A\right) + G^R \bullet \Sigma_{\mathrm{dyn}}^K \bullet G^A
    &= G^R \bullet \left(\Delta_{\mathrm{eff}}^K + \Sigma_{\mathrm{dyn}}^K\right) \bullet G^A \\
    &= \left(1 + G^R \bullet \Sigma_{\mathrm{tot}}^R\right) \bullet G_0^K \bullet \left(1 + \Sigma_{\mathrm{tot}}^A \bullet G^A\right) + G^R \bullet \Sigma_{\mathrm{tot}}^K \bullet G^A \, ,
\end{align}
since $\Sigma_{\mathrm{tot}}^K = \Sigma_{\mathrm{dyn}}^K$, $G^R \bullet (G_0^R)^{-1} = 1 + G^R \bullet \Sigma_{\mathrm{tot}}^R$, and $(G_0^A)^{-1} \bullet G^A = 1 + \Sigma_{\mathrm{tot}}^A \bullet G^A$. $\checkmark$
:::

Separating $\Sigma_{\mathrm{H}}$ from $\Sigma_{\mathrm{dyn}}$ has an immediate analytic consequence: because $\Sigma_{\mathrm{dyn}}^{R/A}(\nu) = \mathcal{O}(1/\nu)$ vanishes at infinity, the dynamic self-energy satisfies the standard (unsubtracted) Kramers-Kronig relations directly, whereas $\Sigma_{\mathrm{tot}}^R(\nu) \to \Sigma_{\mathrm{H}}^R$ requires subtracting the static asymptote before applying a Hilbert transform.

:::{danger} To do
- Discuss fluctuation-dissipation theorem in equilibrium.
:::

(four-point-vertex)=
### Four-point vertex

The Keldysh rotation for the four-point vertex is defined as
\begin{align}
    F^{k_1 k_2 k_3 k_4} = D^{k_1 c_1} D^{k_3 c_3} F^{c_1 c_2 c_3 c_4} (D^{-1})^{c_2 k_2} (D^{-1})^{c_4 k_4} \, .
\end{align}
This leads to a $2^4=16$-component object in Keldysh space. As for the self-energy, the component that vanishes identically due to causality is the one where all Keldysh indices are $2$,
\begin{align}
    F^{2222} = 0 \, .
\end{align} 

For an *instantaneous* bare interaction (i.e., local in time), such as, e.g.,  the Hubbard interaction, the bare interaction strongly simplifies in Keldysh space, taking the form
\begin{align}
    F_0^{k_1 k_2 k_3 k_4} =
    \begin{cases}
        F_0 / 2 & \text{if } k_1 + k_2 + k_3 + k_4 \text{ odd} \\
        0 & \text{otherwise}\, .
    \end{cases}
\end{align}

:::{dropdown} Explicit calculation

For an instantaneous interaction, we have in contour space that
\begin{align}
    F_0^{c_1 c_2 c_3 c_4} = -c_1 \delta_{c_1=c_2=c_3=c_4} F_0 \, ,
\end{align}
where $F_0$ encodes all other dependencies (e.g., time, momentum, spin, ...). Performing the Keldysh rotation and using that $D^{-1} = D^T$, we find
\begin{align}
    F_0^{k_1 k_2 k_3 k_4} &= D^{k_1 c_1} D^{k_3 c_3} (-c_1 \delta_{c_1=c_2=c_3=c_4} F_0) (D^{-1})^{c_2 k_2} (D^{-1})^{c_4 k_4} \\
    &= - F_0 D^{k_1 c_1} D^{k_3 c_3} \ c \ (D^{-1})^{c_2 k_2} (D^{-1})^{c_4 k_4} \\
    &= - F_0 \left[ D^{k_1 | -} D^{k_3 | -} (-1) (D^{-1})^{- | k_2} (D^{-1})^{- | k_4} + D^{k_1 | +} D^{k_3 | +} (D^{-1})^{+ | k_2} (D^{-1})^{+ | k_4} \right] \\
    &= F_0 \left[ D^{k_1 | -} D^{k_3 | -} D^{k_2 | -} D^{k_4 | -} -  D^{k_1 | +} D^{k_3 | +} D^{k_2 | +} D^{k_4 | +}\right]\, .
\end{align}
Now, inserting the elements of the transformation matrix $D$,
\begin{align}
    D^{k | -} &= \frac{1}{\sqrt{2}}\, ; & & &
    D^{k | +} &= \frac{1}{\sqrt{2}} (-1)^{k} \, ,
\end{align}
we find
\begin{align}
    F_0^{k_1 k_2 k_3 k_4} &= \frac{F_0}{4} \left[ 1 - (-1)^{k_1 + k_2 + k_3 + k_4} \right] \\
    &=
    \begin{cases}
        F_0 / 2 & \text{if } k_1 + k_2 + k_3 + k_4 \text{ odd} \\
        0 & \text{otherwise}\, .
    \end{cases}
\end{align}
:::

(bosonic-keldysh-indices-and-reduced-two-particle-structure)=
## Bosonic Keldysh indices and reduced two-particle structure

Treating every two-particle bubble, polarization, susceptibility, screened interaction, and Hedin vertex as a $2^4 = 16$-component Keldysh tensor is algebraically straightforward, but it hides a large exact reduction. Whenever the bare interaction is built from *branch-local* fermion bilinears (including both instantaneous Hubbard interactions and retarded boson-mediated interactions such as Holstein phonons), only two of the four Keldysh combinations on each leg pair ever couple to the interaction. Projecting onto this branch-diagonal subspace introduces *bosonic Keldysh indices* $\kappa \in \{1, 2\}$, collapses every one-frequency bosonic object to a $2\times 2$ matrix with the exact same causal layout as $G$ and $\Sigma$, and reduces every Hedin vertex to an $8$-component object.

(bare-three-point-keldysh-vertex)=
### Motivation and bare three-point Keldysh vertex

Consider a branch-local fermion bilinear on contour branch $c \in \{-, +\}$, such as a density $n^c(t) = \overline{c}^c(t) c^c(t)$ or a pair field $c^c(t) c^c(t)$. Rotating its single contour index with the exact same Keldysh transformation matrix $D$ defined in the [propagator section](#keldysh-propagator) defines a bosonic component labeled by the *bosonic Keldysh index* $\kappa \in \{1, 2\}$ ($\kappa = 1$: quantum; $\kappa = 2$: classical):
\begin{align}
    n^\kappa(t) &= \sum_{c \in \{-, +\}} D^{\kappa c}\, \overline{c}^c(t)\, c^c(t)
    = \sum_{k_1, k_2 \in \{1, 2\}} [\gamma_0^\kappa]_{k_1 k_2}\, \overline{c}^{k_1}(t)\, c^{k_2}(t)\, .
\end{align}
Here we expressed the contour fields in the rotated basis via $c^c = \sum_k (D^{-1})^{ck} c^k = \sum_k D^{kc} c^k$ (using $D^{-1} = D^{\mathsf{T}}$) and defined the *bare three-point Keldysh vertex* $\gamma_0^\kappa$ by
\begin{align}
    [\gamma_0^\kappa]_{k_1 k_2} &\equiv \sum_{c \in \{-, +\}} D^{\kappa c}\, D^{k_1 c}\, D^{k_2 c}
    = \frac{1}{2\sqrt{2}} \left[ 1 + (-1)^{\kappa + k_1 + k_2} \right]\, .
\end{align}
Written out as $2\times 2$ matrices in the fermionic Keldysh indices $(k_1, k_2)$, the two components are
\begin{align}
    \gamma_0^1 &= \frac{1}{\sqrt{2}}
    \begin{pmatrix}
        0 & 1 \\
        1 & 0
    \end{pmatrix} \quad (\kappa = 1,\ \text{quantum})\, , &
    \gamma_0^2 &= \frac{1}{\sqrt{2}}
    \begin{pmatrix}
        1 & 0 \\
        0 & 1
    \end{pmatrix} \quad (\kappa = 2,\ \text{classical})\, .
\end{align}
These two matrices are real, symmetric ($[\gamma_0^\kappa]_{k_1 k_2} = [\gamma_0^\kappa]_{k_2 k_1}$), and *orthonormal* under the matrix trace:
\begin{align}
    \operatorname{tr}\!\left(\gamma_0^{\kappa_1}\, \gamma_0^{\kappa_2}\right) = \delta_{\kappa_1 \kappa_2}\, .
\end{align}
They span the two-dimensional subspace of branch-diagonal bilinears, $n^1 = \frac{1}{\sqrt{2}}(\overline{c}^- c^- - \overline{c}^+ c^+)$ and $n^2 = \frac{1}{\sqrt{2}}(\overline{c}^- c^- + \overline{c}^+ c^+)$. The orthogonal two-dimensional complement (spanned by the Pauli matrices $\sigma_y$ and $\sigma_z$) corresponds to branch-mixing bilinears $\overline{c}^- c^+$ and $\overline{c}^+ c^-$, which never couple to any interaction built from branch-local bilinears.

Throughout the remainder of this page, projected objects keep the *same symbol* as their unprojected counterparts ($F_0, W, \widetilde{W}, P, \chi, \gamma, \overline{\gamma}$): whether an object is represented in the full four-index Keldysh basis or in the reduced bosonic basis is read directly from its Keldysh superscripts (two bosonic indices $\kappa_1, \kappa_2$ for one-frequency bosonic objects, or one bosonic and two fermionic indices $\kappa;\, k_a k_b$ for Hedin vertices).

For an instantaneous bare interaction, rotating the diagonal contour matrix $F_0^{c_1 c_2} = -c_1 \delta_{c_1 c_2} F_0 = \operatorname{diag}(F_0, -F_0)$ yields the projected $2\times 2$ bare interaction matrix
\begin{align}
    \left(F_0^{\kappa_1 \kappa_2}\right) = D
    \begin{pmatrix}
        F_0 & 0 \\
        0 & -F_0
    \end{pmatrix}
    D^{-1} =
    \begin{pmatrix}
        0 & F_0 \\
        F_0 & 0
    \end{pmatrix}\, ,
\end{align}
and the $16$-component bare vertex of the [section above](#four-point-vertex) factorizes identically in all three channel leg pairings ($\overline{ph}$, $pp$, and $ph$):
\begin{align}
    F_0^{k_1 k_2 k_3 k_4} &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_3 k_4}\, F_0^{\kappa_1 \kappa_2}\, [\gamma_0^{\kappa_2}]_{k_1 k_2} && (\overline{ph}\ \text{pairing}) \\
    &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_2 k_4}\, F_0^{\kappa_1 \kappa_2}\, [\gamma_0^{\kappa_2}]_{k_1 k_3} && (pp\ \text{pairing}) \\
    &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_1 k_4}\, F_0^{\kappa_1 \kappa_2}\, [\gamma_0^{\kappa_2}]_{k_2 k_3} && (ph\ \text{pairing})\, .
\end{align}

:::{dropdown} Explicit calculation
Starting from $F_0^{c_1 c_2 c_3 c_4} = -c_1 \delta_{c_1=c_2=c_3=c_4} F_0$ in the [section above](#four-point-vertex), we can split the four-way Kronecker delta across any pair partition $(a, b) \mid (d, e)$ of $\{1, 2, 3, 4\}$:
\begin{align}
    -c_1 \delta_{c_1=c_2=c_3=c_4} F_0 = \sum_{c_A, c_B \in \{-, +\}} \delta_{c_a c_A} \delta_{c_b c_A}\, F_0^{c_A c_B}\, \delta_{c_d c_B} \delta_{c_e c_B}\, , \qquad
    F_0^{c_A c_B} \equiv -c_A \delta_{c_A c_B} F_0\, .
\end{align}
Applying the Keldysh rotation with $D^{-1} = D^{\mathsf{T}}$ and inserting the orthogonality relation $\sum_{\kappa \in \{1,2\}} D^{\kappa c} D^{\kappa c'} = \delta_{c c'}$ twice gives
\begin{align}
    F_0^{k_1 k_2 k_3 k_4} &= \sum_{c_A, c_B} D^{k_a c_A} D^{k_b c_A}\, F_0^{c_A c_B}\, D^{k_d c_B} D^{k_e c_B} \\
    &= \sum_{\kappa_1, \kappa_2} \left( \sum_{c_A} D^{\kappa_1 c_A} D^{k_a c_A} D^{k_b c_A} \right) \left( \sum_{c_A', c_B'} D^{\kappa_1 c_A'} F_0^{c_A' c_B'} D^{\kappa_2 c_B'} \right) \left( \sum_{c_B} D^{\kappa_2 c_B} D^{k_d c_B} D^{k_e c_B} \right) \\
    &= \sum_{\kappa_1, \kappa_2} [\gamma_0^{\kappa_1}]_{k_a k_b}\, F_0^{\kappa_1 \kappa_2}\, [\gamma_0^{\kappa_2}]_{k_d k_e}\, .
\end{align}
Computing the $2\times 2$ matrix explicitly,
\begin{align}
    \left(F_0^{\kappa_1 \kappa_2}\right) = D \begin{pmatrix} F_0 & 0 \\ 0 & -F_0 \end{pmatrix} D^{-1}
    = \frac{F_0}{2} \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix}
    = \begin{pmatrix} 0 & F_0 \\ F_0 & 0 \end{pmatrix}\, .
\end{align}
Choosing $(a, b) \mid (d, e)$ to be $(3, 4) \mid (1, 2)$, $(2, 4) \mid (1, 3)$, or $(1, 4) \mid (2, 3)$ yields the three factorizations above identically. $\checkmark$
:::

(retarded-boson-interactions)=
:::{note} Retarded boson-mediated interactions (e.g. Holstein phonons)
Branch locality is not restricted to instantaneous interactions. Consider a Hubbard-Holstein model with local electron-phonon coupling $H_{\mathrm{e\text{-}ph}} = g (b + b^\dagger)(n_\uparrow + n_\downarrow)$ and bare phonon propagator $D_0$. On the Keldysh contour, the coupling $-g \int_{\mathcal{C}} dt\, x(t)\, n(t)$ pairs the phonon displacement $x^c(t)$ with the *same-branch* fermion density $n^c(t)$. Integrating out the quadratic phonon field yields a retarded density-channel bare interaction whose two leg pairs sit at different times and different contour branches $c_1, c_2 \in \{-, +\}$, while each individual pair remains strictly branch-local:
\begin{align}
    F_{0,d}^{c_1 c_2 c_3 c_4}(\omega) &= \delta_{c_1 c_4}\, \delta_{c_2 c_3}\, F_{0,d}^{c_1 c_2}(\omega)\, , &
    F_{0,d}^{c_1 c_2}(\omega) &= (-c_1)\delta_{c_1 c_2}(-U) - 2 g^2 (-c_1)(-c_2)\, D_0^{c_1 c_2}(\omega)\, ,
\end{align}
where the factor of $2$ comes from the spin sum of the charge density $n_\uparrow + n_\downarrow$ in the density ($d$) channel. Because the contour sign factors $(-c_1)(-c_2)$ act as $\sigma_z = \operatorname{diag}(1, -1)$ and $D \sigma_z D^{-1} = \sigma_x$, rotating the correlation-type phonon propagator $(D_0^{\kappa_2 \kappa_1}) = \bigl(\begin{smallmatrix} 0 & D_0^A \\ D_0^R & D_0^K \end{smallmatrix}\bigr)$ maps $\sigma_z D_0 \sigma_z$ into $\sigma_x D_0 \sigma_x$, automatically producing the exact same vertex-type $2\times 2$ layout:
\begin{align}
    \left(F_{0,d}^{\kappa_1 \kappa_2}(\omega)\right) = -U \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} - 2 g^2 \begin{pmatrix} D_0^K(\omega) & D_0^R(\omega) \\ D_0^A(\omega) & 0 \end{pmatrix}\, ,
\end{align}
with a nonzero bare Keldysh component $F_{0,d}^K(\omega) = -2g^2 D_0^K(\omega)$ and causal zero $F_{0,d}^{22}(\omega) = 0$. All $2\times 2$ bosonic equations below therefore remain exact for retarded boson-mediated interactions in their channel.
:::

(projected-bosonic-objects)=
### Projected $2\times 2$ bosonic objects and bare bubbles

In the [channel-native frequency parametrizations](frequency_parametrizations.md), the four legs of every channel $r \in \{\overline{ph}, pp, ph\}$ split into one leg pair carrying total frequency $-\omega$ (the $\nu'$ pair: $(3, 4)$ in $\overline{ph}$, $(2, 4)$ in $pp$, and $(1, 4)$ in $ph$) and one leg pair carrying total frequency $+\omega$ (the $\nu$ pair: $(1, 2)$ in $\overline{ph}$, $(1, 3)$ in $pp$, and $(2, 3)$ in $ph$).

For vertex-type bosonic objects such as the screened interaction $W^r(\omega)$ (and its decaying part $\widetilde{W}^r(\omega) = W^r(\omega) - F_0$), which carry vertex-type Fourier exponentials $e^{-i\nu_j t_j}$, placing the first bosonic index $\kappa_1$ on the $-\omega$ pair and $\kappa_2$ on the $+\omega$ pair matches the index order of the self-energy $\Sigma^{k_1 k_2}(\nu)$ (whose first leg carries $-\nu$ and second leg carries $+\nu$). Because $\widetilde{W}^r = F_0 \bullet \chi^r \bullet F_0$ carries a bare vertex at each end, both $W^r$ and $\widetilde{W}^r$ lie *identically* inside the four-dimensional subspace spanned by $\gamma_0^1$ and $\gamma_0^2$:
\begin{align}
    W^{\overline{ph},\, k_1 k_2 k_3 k_4}(\omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_3 k_4}\, W^{\overline{ph},\, \kappa_1 \kappa_2}(\omega)\, [\gamma_0^{\kappa_2}]_{k_1 k_2}\, , \\
    W^{pp,\, k_1 k_2 k_3 k_4}(\omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_2 k_4}\, W^{pp,\, \kappa_1 \kappa_2}(\omega)\, [\gamma_0^{\kappa_2}]_{k_1 k_3}\, , \\
    W^{ph,\, k_1 k_2 k_3 k_4}(\omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} [\gamma_0^{\kappa_1}]_{k_1 k_4}\, W^{ph,\, \kappa_1 \kappa_2}(\omega)\, [\gamma_0^{\kappa_2}]_{k_2 k_3}\, .
\end{align}
By orthonormality $\operatorname{tr}(\gamma_0^{\kappa_1}\gamma_0^{\kappa_2}) = \delta_{\kappa_1 \kappa_2}$, the inverse projection carries no extra prefactor:
\begin{align}
    W^{\overline{ph},\, \kappa_1 \kappa_2}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_1}]_{k_3 k_4}\, W^{\overline{ph},\, k_1 k_2 k_3 k_4}(\omega)\, [\gamma_0^{\kappa_2}]_{k_1 k_2}\, , \\
    W^{pp,\, \kappa_1 \kappa_2}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_1}]_{k_2 k_4}\, W^{pp,\, k_1 k_2 k_3 k_4}(\omega)\, [\gamma_0^{\kappa_2}]_{k_1 k_3}\, , \\
    W^{ph,\, \kappa_1 \kappa_2}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_1}]_{k_1 k_4}\, W^{ph,\, k_1 k_2 k_3 k_4}(\omega)\, [\gamma_0^{\kappa_2}]_{k_2 k_3}\, .
\end{align}

Correlation-type bosonic objects (bare bubbles $\chi_0^r$, polarizations $P^r$, and susceptibilities $\chi^r$, written in correlation slot order $k_4 k_3 k_2 k_1$ with Fourier exponentials $e^{+i\nu_j t_j}$) project onto the exact same leg pairs, with the first index $\kappa_2$ on the $+\omega$ pair and the second index $\kappa_1$ on the $-\omega$ pair, matching the propagator $G^{k_2 k_1}(\nu)$:
\begin{align}
    \chi^{\overline{ph},\, \kappa_2 \kappa_1}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_2}]_{k_2 k_1}\, \chi^{\overline{ph},\, k_4 k_3 k_2 k_1}(\omega)\, [\gamma_0^{\kappa_1}]_{k_4 k_3}\, , \\
    \chi^{pp,\, \kappa_2 \kappa_1}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_2}]_{k_3 k_1}\, \chi^{pp,\, k_4 k_3 k_2 k_1}(\omega)\, [\gamma_0^{\kappa_1}]_{k_4 k_2}\, , \\
    \chi^{ph,\, \kappa_2 \kappa_1}(\omega) &= \sum_{k_1, k_2, k_3, k_4} [\gamma_0^{\kappa_2}]_{k_4 k_1}\, \chi^{ph,\, k_4 k_3 k_2 k_1}(\omega)\, [\gamma_0^{\kappa_1}]_{k_3 k_2}\, ,
\end{align}
and identically for the polarizations $P^{r,\, \kappa_2 \kappa_1}(\omega)$ and integrated bare bubbles $P_{0,r}^{\kappa_2 \kappa_1}(\omega)$.

With these projections, for a causal propagator every two-index bosonic object takes the *exact same* Keldysh matrix layout as $G^{k_2 k_1}$ and $\Sigma^{k_1 k_2}$ in every channel $r \in \{\overline{ph}, pp, ph\}$:
\begin{align}
    \left(G^{k_2 k_1}\right) &= \begin{pmatrix} 0 & G^A \\ G^R & G^K \end{pmatrix}\, , &
    \left(P^{r,\, \kappa_2 \kappa_1}\right) &= \begin{pmatrix} 0 & P^{r, A} \\ P^{r, R} & P^{r, K} \end{pmatrix}\, , &
    \left(\chi^{r,\, \kappa_2 \kappa_1}\right) &= \begin{pmatrix} 0 & \chi^{r, A} \\ \chi^{r, R} & \chi^{r, K} \end{pmatrix}\, , \\
    \left(\Sigma^{k_1 k_2}\right) &= \begin{pmatrix} \Sigma^K & \Sigma^R \\ \Sigma^A & 0 \end{pmatrix}\, , &
    \left(F_0^{\kappa_1 \kappa_2}\right) &= \begin{pmatrix} F_0^K & F_0^R \\ F_0^A & 0 \end{pmatrix}\, , &
    \left(W^{r,\, \kappa_1 \kappa_2}\right) &= \begin{pmatrix} W^{r, K} & W^{r, R} \\ W^{r, A} & 0 \end{pmatrix}\, .
\end{align}
Every correlation-type object ($G, P^r, \chi^r$) has its causality zero at $[1, 1]$ (quantum-quantum) and its retarded component at $[2, 1]$; every vertex-type object ($\Sigma, F_0, W^r, \widetilde{W}^r$) has its causality zero at $[2, 2]$ (classical-classical) and its retarded component at $[1, 2]$. Every retarded component $P^{r, R}(\omega)$, $\chi^{r, R}(\omega)$, and $W^{r, R}(\omega)$ is analytic in the upper half of the complex $\omega$ plane, $\operatorname{Im}\omega > 0$.

(physical-susceptibility-slots)=
:::{important} Reading the physical susceptibility out of the $16$ slots
Expanding $\chi^{ph,\, \kappa_2 \kappa_1} = \sum_{k_1 \dots k_4} [\gamma_0^{\kappa_2}]_{k_4 k_1}\, \chi^{ph,\, k_4 k_3 k_2 k_1}\, [\gamma_0^{\kappa_1}]_{k_3 k_2}$ gives the exact four-slot linear combinations in correlation slot order $\chi^{k_4 k_3 k_2 k_1}$ (suppressing the $ph$ label on the right-hand side):
\begin{align}
    \chi^{ph, R} &= \chi^{ph,\, 21} = \frac{1}{2} \left( \chi^{2212} + \chi^{2122} + \chi^{1211} + \chi^{1121} \right)\, , \\
    \chi^{ph, A} &= \chi^{ph,\, 12} = \frac{1}{2} \left( \chi^{2221} + \chi^{1222} + \chi^{1112} + \chi^{2111} \right)\, , \\
    \chi^{ph, K} &= \chi^{ph,\, 22} = \frac{1}{2} \left( \chi^{2222} + \chi^{2112} + \chi^{1221} + \chi^{1111} \right)\, , \\
    \chi^{ph,\, 11} &= \frac{1}{2} \left( \chi^{1122} + \chi^{2211} + \chi^{1212} + \chi^{2121} \right) = 0\, .
\end{align}
On bare bubbles and ladders, the last two slots of $\chi^{ph, R}$ and $\chi^{ph, A}$ vanish and the first two coincide, leaving $\chi^{ph, R} = \chi^{2212}$ and $\chi^{ph, A} = \chi^{2221}$, while $\chi^{1111} = 0$. With the orthonormal factor $\frac{1}{2}$ from $\gamma_0^{\kappa_2}\gamma_0^{\kappa_1}$, the retarded susceptibility $\chi_{d/m}^R(\omega)$ carries the exact single-spin normalization of the Matsubara susceptibility $\chi_{d/m} = P^{ph} / (1 \pm U P^{ph})$ in the [$GW$ approximation](gw_approximation.md#polarization-and-screened-interaction-in-the-ph-channel).

In particular, the Keldysh susceptibility $\chi^{ph, K}$ is *not* the single slot $\chi^{2222}$ alone: it is the four-slot $\gamma_0^2$–$\gamma_0^2$ projection, which includes the $G^R G^A + G^A G^R$ contributions $\chi^{2112} + \chi^{1221}$. It is this projected component $\chi^{ph, K}(\omega)$ that obeys the bosonic fluctuation-dissipation theorem in thermal equilibrium,
\begin{align}
    \chi^{ph, K}(\omega) = \coth\!\left(\frac{\omega}{2T}\right) \left[ \chi^{ph, R}(\omega) - \chi^{ph, A}(\omega) \right]\, .
\end{align}
:::

The projected bare $2\times 2$ bubbles can be computed directly from $G$ as matrix traces in Keldysh space, without ever constructing $16$-component intermediate bubbles:
\begin{align}
    P_{0,ph}^{\kappa_2 \kappa_1}(\omega) &= \zeta \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(\nu + \omega)\, \gamma_0^{\kappa_1}\, G(\nu) \right]\, , \\
    P_{0,\overline{ph}}^{\kappa_2 \kappa_1}(\omega) &= \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(\nu + \omega)\, \gamma_0^{\kappa_1}\, G(\nu) \right] = \zeta\, P_{0,ph}^{\kappa_2 \kappa_1}(\omega)\, , \\
    P_{0,pp}^{\kappa_2 \kappa_1}(\omega) &= \frac{1}{2} \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(-\nu - \omega)^{\mathsf{T}}\, \gamma_0^{\kappa_1}\, G(\nu) \right]\, ,
\end{align}
where the loop measure is $\int_\nu = \zeta i \int \frac{d\nu}{2\pi}$ (i.e. $\int \frac{d\nu}{2\pi i}$ for fermions, together with $\int_{\mathrm{BZ}} \frac{d^d k}{(2\pi)^d}$ on a $d$-dimensional lattice, as in [frequency parametrizations](frequency_parametrizations.md)). Expanding the traces yields the explicit $ph$ components (with $P_{0,\overline{ph}}^{R,A,K} = \zeta\, P_{0,ph}^{R,A,K}$):
\begin{align}
    P_{0,ph}^{R}(\omega) &= \frac{\zeta}{2} \int_\nu \left[ G^{R}(\nu + \omega)\, G^{K}(\nu) + G^{K}(\nu + \omega)\, G^{A}(\nu) \right]\, , \\
    P_{0,ph}^{A}(\omega) &= \frac{\zeta}{2} \int_\nu \left[ G^{A}(\nu + \omega)\, G^{K}(\nu) + G^{K}(\nu + \omega)\, G^{R}(\nu) \right]\, , \\
    P_{0,ph}^{K}(\omega) &= \frac{\zeta}{2} \int_\nu \left[ G^{K}(\nu + \omega)\, G^{K}(\nu) + G^{R}(\nu + \omega)\, G^{A}(\nu) + G^{A}(\nu + \omega)\, G^{R}(\nu) \right]\, ,
\end{align}
with $P_{0,ph}^{11}(\omega) = \frac{\zeta}{2} \int_\nu \left[ G^R(\nu + \omega) G^R(\nu) + G^A(\nu + \omega) G^A(\nu) \right] = 0$, and the explicit $pp$ components:
\begin{align}
    P_{0,pp}^{R}(\omega) &= \frac{1}{4} \int_\nu \left[ G^{K}(\nu)\, G^{A}(-\nu - \omega) + G^{A}(\nu)\, G^{K}(-\nu - \omega) \right]\, , \\
    P_{0,pp}^{A}(\omega) &= \frac{1}{4} \int_\nu \left[ G^{K}(\nu)\, G^{R}(-\nu - \omega) + G^{R}(\nu)\, G^{K}(-\nu - \omega) \right]\, , \\
    P_{0,pp}^{K}(\omega) &= \frac{1}{4} \int_\nu \left[ G^{K}(\nu)\, G^{K}(-\nu - \omega) + G^{R}(\nu)\, G^{R}(-\nu - \omega) + G^{A}(\nu)\, G^{A}(-\nu - \omega) \right]\, ,
\end{align}
with $P_{0,pp}^{11}(\omega) = \frac{1}{4} \int_\nu \left[ G^R(\nu) G^A(-\nu - \omega) + G^A(\nu) G^R(-\nu - \omega) \right] = 0$.

:::{dropdown} Explicit calculation
Inserting the channel-native bare bubbles from [frequency parametrizations](frequency_parametrizations.md), $[\chi_0^{\overline{ph}}]^{k_4 k_3 k_2 k_1}(\nu, \omega) = G^{k_4 k_1}(\nu) G^{k_2 k_3}(\nu + \omega)$, $[\chi_0^{pp}]^{k_4 k_3 k_2 k_1}(\nu, \omega) = \frac{1}{2} G^{k_4 k_1}(\nu) G^{k_2 k_3}(-\nu - \omega)$, and $[\chi_0^{ph}]^{k_4 k_3 k_2 k_1}(\nu, \omega) = \zeta G^{k_2 k_1}(\nu) G^{k_4 k_3}(\nu + \omega)$, into the projections above and using the symmetry $[\gamma_0^\kappa]_{ab} = [\gamma_0^\kappa]_{ba}$ gives
\begin{align}
    P_{0,ph}^{\kappa_2 \kappa_1}(\omega) &= \zeta \int_\nu \sum_{k_1 \dots k_4} [\gamma_0^{\kappa_2}]_{k_1 k_4}\, G^{k_4 k_3}(\nu + \omega)\, [\gamma_0^{\kappa_1}]_{k_3 k_2}\, G^{k_2 k_1}(\nu)
    = \zeta \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(\nu + \omega)\, \gamma_0^{\kappa_1}\, G(\nu) \right]\, , \\
    P_{0,\overline{ph}}^{\kappa_2 \kappa_1}(\omega) &= \int_\nu \sum_{k_1 \dots k_4} [\gamma_0^{\kappa_2}]_{k_1 k_2}\, G^{k_2 k_3}(\nu + \omega)\, [\gamma_0^{\kappa_1}]_{k_3 k_4}\, G^{k_4 k_1}(\nu)
    = \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(\nu + \omega)\, \gamma_0^{\kappa_1}\, G(\nu) \right]\, , \\
    P_{0,pp}^{\kappa_2 \kappa_1}(\omega) &= \frac{1}{2} \int_\nu \sum_{k_1 \dots k_4} [\gamma_0^{\kappa_2}]_{k_1 k_3}\, [G(-\nu - \omega)^{\mathsf{T}}]^{k_3 k_2}\, [\gamma_0^{\kappa_1}]_{k_2 k_4}\, G^{k_4 k_1}(\nu)
    = \frac{1}{2} \int_\nu \operatorname{tr}\!\left[ \gamma_0^{\kappa_2}\, G(-\nu - \omega)^{\mathsf{T}}\, \gamma_0^{\kappa_1}\, G(\nu) \right]\, .
\end{align}
Writing $G_+ \equiv G(\nu + \omega)$ and $G \equiv G(\nu)$, and using $\gamma_0^1 = \sigma_x / \sqrt{2}$, $\gamma_0^2 = \mathbb{1} / \sqrt{2}$ with $G = \bigl(\begin{smallmatrix} 0 & G^A \\ G^R & G^K \end{smallmatrix}\bigr)$, the four matrix traces for $P_{0,ph}$ are
\begin{align}
    \operatorname{tr}\!\left[\gamma_0^2 G_+ \gamma_0^1 G\right] &= \frac{1}{2} \operatorname{tr}\!\left[ \begin{pmatrix} 0 & G_+^A \\ G_+^R & G_+^K \end{pmatrix} \begin{pmatrix} G^R & G^K \\ 0 & G^A \end{pmatrix} \right] = \frac{1}{2}\left( G_+^R G^K + G_+^K G^A \right)\, , \\
    \operatorname{tr}\!\left[\gamma_0^1 G_+ \gamma_0^2 G\right] &= \frac{1}{2} \operatorname{tr}\!\left[ \begin{pmatrix} G_+^R & G_+^K \\ 0 & G_+^A \end{pmatrix} \begin{pmatrix} 0 & G^A \\ G^R & G^K \end{pmatrix} \right] = \frac{1}{2}\left( G_+^A G^K + G_+^K G^R \right)\, , \\
    \operatorname{tr}\!\left[\gamma_0^2 G_+ \gamma_0^2 G\right] &= \frac{1}{2} \operatorname{tr}\!\left[ \begin{pmatrix} 0 & G_+^A \\ G_+^R & G_+^K \end{pmatrix} \begin{pmatrix} 0 & G^A \\ G^R & G^K \end{pmatrix} \right] = \frac{1}{2}\left( G_+^K G^K + G_+^R G^A + G_+^A G^R \right)\, , \\
    \operatorname{tr}\!\left[\gamma_0^1 G_+ \gamma_0^1 G\right] &= \frac{1}{2} \operatorname{tr}\!\left[ \begin{pmatrix} G_+^R & G_+^K \\ 0 & G_+^A \end{pmatrix} \begin{pmatrix} G^R & G^K \\ 0 & G^A \end{pmatrix} \right] = \frac{1}{2}\left( G_+^R G^R + G_+^A G^A \right)\, .
\end{align}
In $P_{0,ph}^{11}$, both $G^R(\nu + \omega) G^R(\nu)$ and $G^A(\nu + \omega) G^A(\nu)$ are analytic in one half of the complex $\nu$ plane and decay as $1/\nu^2$ at infinity, so closing the integration contour in that half-plane gives $P_{0,ph}^{11}(\omega) = 0$.

For $P_{0,pp}$, transposing $\overline{G} \equiv G(-\nu - \omega)$ swaps its retarded and advanced slots, $\overline{G}^{\mathsf{T}} = \bigl(\begin{smallmatrix} 0 & \overline{G}^R \\ \overline{G}^A & \overline{G}^K \end{smallmatrix}\bigr)$, which exchanges $R \leftrightarrow A$ on the first factor of each trace above. Thus $P_{0,pp}^{21} = P_{0,pp}^R$ pairs $G^K(\nu)$ with $G^A(-\nu - \omega)$ and $G^A(\nu)$ with $G^K(-\nu - \omega)$: because of the minus sign in front of $\omega$, $G^A(-\nu - \omega)$ is analytic in the *upper* half-plane of $\omega$ (and after shifting $\nu \to -\nu' - \omega$ in the second term, $G^A(-\nu' - \omega)$ is likewise analytic in $\operatorname{Im}\omega > 0$). For the same reason, in $P_{0,pp}^{11}$, $G^R(\nu)$ and $G^A(-\nu - \omega)$ are both analytic in the upper half-plane of $\nu$, while $G^A(\nu)$ and $G^R(-\nu - \omega)$ are both analytic in the lower half-plane of $\nu$, so $P_{0,pp}^{11}(\omega) = 0$ by analyticity. $\checkmark$
:::

(bosonic-dyson-equation-keldysh)=
### Bosonic Dyson equation in Keldysh components

With the orthonormal $\gamma_0^\kappa$ projection, the $16$-component bosonic [SBE equations](single_boson_exchange.md#sbe-equations) collapse without a single extra factor of $2$ to ordinary $2\times 2$ matrix equations in bosonic Keldysh space (at every fixed bosonic transfer variable $(\omega, \mathbf{q})$ and in every channel $r \in \{\overline{ph}, pp, ph\}$ and decoupled spin channel):
\begin{align}
    W^r &= F_0 + F_0\, P^r\, W^r = F_0 + W^r\, P^r\, F_0\, , \\
    \chi^r &= P^r + P^r\, F_0\, \chi^r = P^r + \chi^r\, F_0\, P^r\, , \\
    \widetilde{W}^r &= W^r - F_0 = F_0\, \chi^r\, F_0\, .
\end{align}
Once the causality zeros $P^{r,\, 11} = 0$ and $F_0^{22} = 0$ hold, the matrices $1 - F_0 P^r$ and $1 - P^r F_0$ are triangular, and the $2\times 2$ equations can be inverted in closed form in complete structural analogy with the fermionic [Dyson equation](#dyson-equation) earlier on this page. Allowing a general bare Keldysh component $F_0^K$ (as in the [retarded boson-mediated case](#retarded-boson-interactions)) and preserving matrix multiplication order for multi-orbital systems:
\begin{align}
    \chi^{r, R} &= \left(1 - P^{r, R} F_0^R\right)^{-1} P^{r, R}\, , &
    \chi^{r, A} &= \left(1 - P^{r, A} F_0^A\right)^{-1} P^{r, A}\, , \\
    W^{r, R} &= \left(1 - F_0^R P^{r, R}\right)^{-1} F_0^R\, , &
    W^{r, A} &= \left(1 - F_0^A P^{r, A}\right)^{-1} F_0^A\, , \\
    W^{r, K} &= \left(1 + W^{r, R} P^{r, R}\right) F_0^K \left(1 + P^{r, A} W^{r, A}\right) + W^{r, R}\, P^{r, K}\, W^{r, A}\, .
\end{align}

:::{dropdown} Explicit calculation
Writing out $W^r = F_0 + F_0 P^r W^r$ in $2\times 2$ bosonic Keldysh matrices gives
\begin{align}
    \begin{pmatrix}
        W^{r, K} & W^{r, R} \\
        W^{r, A} & 0
    \end{pmatrix}
    &=
    \begin{pmatrix}
        F_0^K & F_0^R \\
        F_0^A & 0
    \end{pmatrix}
    +
    \begin{pmatrix}
        F_0^K & F_0^R \\
        F_0^A & 0
    \end{pmatrix}
    \begin{pmatrix}
        0 & P^{r, A} \\
        P^{r, R} & P^{r, K}
    \end{pmatrix}
    \begin{pmatrix}
        W^{r, K} & W^{r, R} \\
        W^{r, A} & 0
    \end{pmatrix} \\
    &=
    \begin{pmatrix}
        F_0^K & F_0^R \\
        F_0^A & 0
    \end{pmatrix}
    +
    \begin{pmatrix}
        F_0^R P^{r, R} W^{r, K} + \left(F_0^K P^{r, A} + F_0^R P^{r, K}\right) W^{r, A} & F_0^R P^{r, R} W^{r, R} \\
        F_0^A P^{r, A} W^{r, A} & 0
    \end{pmatrix}\, .
\end{align}
The $[2, 2]$ entry vanishes identically ($W^{r,\, 22} = 0$), and the $[1, 2]$ and $[2, 1]$ entries immediately give $W^{r, R} = (1 - F_0^R P^{r, R})^{-1} F_0^R$ and $W^{r, A} = (1 - F_0^A P^{r, A})^{-1} F_0^A$. Moving $F_0^R P^{r, R} W^{r, K}$ to the left-hand side of the $[1, 1]$ entry yields
\begin{align}
    \left(1 - F_0^R P^{r, R}\right) W^{r, K} = F_0^K \left(1 + P^{r, A} W^{r, A}\right) + F_0^R P^{r, K} W^{r, A}\, .
\end{align}
From $W^{r, R} = F_0^R + W^{r, R} P^{r, R} F_0^R$, we have $(1 - F_0^R P^{r, R})^{-1} = 1 + W^{r, R} P^{r, R}$ and $(1 - F_0^R P^{r, R})^{-1} F_0^R = W^{r, R}$, which directly produces the formula for $W^{r, K}$ above. Multiplying $\chi^r = P^r + P^r F_0 \chi^r$ out in the same way yields $\chi^{r, R}$, $\chi^{r, A}$, and $\chi^{r,\, 11} = 0$. $\checkmark$
:::

For an instantaneous bare interaction, $F_0^K = 0$ and $F_0^R = F_0^A = F_0$, so the first term in $W^{r, K}$ drops out and the equations simplify to
\begin{align}
    \chi^{r, K} &= \left(1 - P^{r, R} F_0\right)^{-1} P^{r, K} \left(1 - F_0 P^{r, A}\right)^{-1}\, , &
    W^{r, K} &= \widetilde{W}^{r, K} = W^{r, R}\, P^{r, K}\, W^{r, A}\, , &
    \widetilde{W}^{r, R/A/K} &= F_0\, \chi^{r, R/A/K}\, F_0\, .
\end{align}
For the Hubbard interaction ($F_{0,d} = -U$, $F_{0,m} = +U$, $F_{0,s} = -2U$), every Matsubara coefficient carries over verbatim: $\chi_d^R = P_d^R / (1 + U P_d^R)$, $\chi_m^R = P_m^R / (1 - U P_m^R)$, $\chi_s^R = P_s^R / (1 + 2 U P_s^R)$, and $\widetilde{W}_{d/m}^{R,A,K} = U^2 \chi_{d/m}^{R,A,K}$, $\widetilde{W}_s^{R,A,K} = 4 U^2 \chi_s^{R,A,K}$.

Notice what happens to the remaining $12$ components of $P^r$ and $\chi^r$ that lie outside the $\gamma_0^{1,2}$ subspace (carrying at least one $\sigma_y$ or $\sigma_z$ projection). Because $F_0$ has rank $2$ on each leg pair, the linear map $\chi^r \mapsto F_0 \bullet \chi^r \bullet F_0$ has rank $4$ on the $16$-dimensional Keldysh space, and every contraction with $F_0$ or $W^r$ annihilates those $12$ branch-mixing components. They decouple completely from $W^r$, $\Delta^r$, and the self-energy $\Sigma$. This explains why $\chi^r$ cannot be recovered by dividing $\widetilde{W}^r$ by $U^2$ in the $16$-component basis (see the [warning on the $GW$ page](gw_approximation.md#chi-not-w-over-u2)), whereas in the physical $2\times 2$ bosonic basis $\widetilde{W}^{r, R/A/K} = F_0\, \chi^{r, R/A/K}\, F_0$ holds component by component.

(projected-hedin-vertices)=
### Projected eight-component Hedin vertices

In the [SBE decomposition](single_boson_exchange.md#sbe-equations), each $U$-reducible vertex factorizes as $\Delta^r = \overline{\gamma}^r \bullet W^r \bullet \gamma^r$. Because $W^r$ lives entirely in the $\{\gamma_0^1, \gamma_0^2\}$ subspace on both of its leg pairs, every contraction of a Hedin vertex with $W^r$ or $F_0$ probes only the projection of its *bosonic leg pair* onto $\gamma_0^\kappa$, while keeping its *fermionic leg pair* in full $2\times 2$ Keldysh space. Writing the bosonic index $\kappa \in \{1, 2\}$ first, followed by the two fermionic Keldysh indices in vertex slot order, the projected eight-component Hedin vertices across all three channels are
\begin{align}
    \overline{ph}:\qquad &
    \gamma^{\overline{ph},\, \kappa;\, k_3 k_4}(\nu', \omega) = \sum_{k_1, k_2} [\gamma_0^\kappa]_{k_1 k_2}\, \gamma^{\overline{ph},\, k_1 k_2 k_3 k_4}(\nu', \omega)\, , &
    \overline{\gamma}^{\overline{ph},\, \kappa;\, k_1 k_2}(\nu, \omega) &= \sum_{k_3, k_4} [\gamma_0^\kappa]_{k_3 k_4}\, \overline{\gamma}^{\overline{ph},\, k_1 k_2 k_3 k_4}(\nu, \omega)\, , \\
    pp:\qquad &
    \gamma^{pp,\, \kappa;\, k_2 k_4}(\nu', \omega) = \sum_{k_1, k_3} [\gamma_0^\kappa]_{k_1 k_3}\, \gamma^{pp,\, k_1 k_2 k_3 k_4}(\nu', \omega)\, , &
    \overline{\gamma}^{pp,\, \kappa;\, k_1 k_3}(\nu, \omega) &= \sum_{k_2, k_4} [\gamma_0^\kappa]_{k_2 k_4}\, \overline{\gamma}^{pp,\, k_1 k_2 k_3 k_4}(\nu, \omega)\, , \\
    ph:\qquad &
    \gamma^{ph,\, \kappa;\, k_1 k_4}(\nu', \omega) = \sum_{k_2, k_3} [\gamma_0^\kappa]_{k_2 k_3}\, \gamma^{ph,\, k_1 k_2 k_3 k_4}(\nu', \omega)\, , &
    \overline{\gamma}^{ph,\, \kappa;\, k_2 k_3}(\nu, \omega) &= \sum_{k_1, k_4} [\gamma_0^\kappa]_{k_1 k_4}\, \overline{\gamma}^{ph,\, k_1 k_2 k_3 k_4}(\nu, \omega)\, .
\end{align}
In every channel, the unit vertex ($\mathbf{1}^{\overline{ph},\, k_1 k_2 k_3 k_4} = \mathbf{1}^{pp,\, k_1 k_2 k_3 k_4} = \delta_{k_1 k_4}\delta_{k_2 k_3}$ and $\mathbf{1}^{ph,\, k_1 k_2 k_3 k_4} = \delta_{k_1 k_2}\delta_{k_3 k_4}$) projects identically onto the bare three-point vertex $\gamma_0^\kappa$. Splitting off the bare unit therefore defines the decaying Hedin-vertex corrections $\widetilde{\gamma}^{r,\, \kappa}$ and $\widetilde{\overline{\gamma}}^{r,\, \kappa}$:
\begin{align}
    \gamma^{r,\, \kappa} &= \gamma_0^\kappa + \widetilde{\gamma}^{r,\, \kappa}\, , &
    \overline{\gamma}^{r,\, \kappa} &= \gamma_0^\kappa + \widetilde{\overline{\gamma}}^{r,\, \kappa}\, .
\end{align}

Both the $U$-reducible vertices $\Delta^r = \overline{\gamma}^r \bullet W^r \bullet \gamma^r$ and the $2\times 2$ polarizations $P^r = \gamma^r \circ \chi_0^r \circ \mathbf{1}^r$ close *exactly* on these eight projected components:
\begin{align}
    \Delta^{\overline{ph},\, k_1 k_2 k_3 k_4}(\nu, \nu', \omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} \gamma^{\overline{ph},\, \kappa_1;\, k_3 k_4}(\nu', \omega)\, W^{\overline{ph},\, \kappa_1 \kappa_2}(\omega)\, \overline{\gamma}^{\overline{ph},\, \kappa_2;\, k_1 k_2}(\nu, \omega)\, , \\
    \Delta^{pp,\, k_1 k_2 k_3 k_4}(\nu, \nu', \omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} \gamma^{pp,\, \kappa_1;\, k_2 k_4}(\nu', \omega)\, W^{pp,\, \kappa_1 \kappa_2}(\omega)\, \overline{\gamma}^{pp,\, \kappa_2;\, k_1 k_3}(\nu, \omega)\, , \\
    \Delta^{ph,\, k_1 k_2 k_3 k_4}(\nu, \nu', \omega) &= \sum_{\kappa_1, \kappa_2 \in \{1, 2\}} \gamma^{ph,\, \kappa_1;\, k_1 k_4}(\nu', \omega)\, W^{ph,\, \kappa_1 \kappa_2}(\omega)\, \overline{\gamma}^{ph,\, \kappa_2;\, k_2 k_3}(\nu, \omega)\, ,
\end{align}
and, viewing each $\gamma^{r,\, \kappa}$ as a $2\times 2$ matrix in its two fermionic Keldysh indices,
\begin{align}
    P^{\overline{ph},\, \kappa_2 \kappa_1}(\omega) &= \int_\nu \operatorname{tr}\!\left[ \gamma^{\overline{ph},\, \kappa_1}(\nu, \omega)\, G(\nu)\, \gamma_0^{\kappa_2}\, G(\nu + \omega) \right]\, , \\
    P^{pp,\, \kappa_2 \kappa_1}(\omega) &= \frac{1}{2} \int_\nu \operatorname{tr}\!\left[ \gamma^{pp,\, \kappa_1}(\nu, \omega)\, G(\nu)\, \gamma_0^{\kappa_2}\, G(-\nu - \omega)^{\mathsf{T}} \right]\, , \\
    P^{ph,\, \kappa_2 \kappa_1}(\omega) &= \zeta \int_\nu \operatorname{tr}\!\left[ \gamma^{ph,\, \kappa_1}(\nu, \omega)\, G(\nu)\, \gamma_0^{\kappa_2}\, G(\nu + \omega) \right]\, .
\end{align}
At unit Hedin vertices ($\gamma^{r,\, \kappa} = \overline{\gamma}^{r,\, \kappa} = \gamma_0^\kappa$), these formulas reduce immediately to the reconstructed $W^r$ and bare bubbles $P_{0,r}$ of the [previous subsection](#projected-bosonic-objects). The remaining eight orthogonal ($\sigma_y, \sigma_z$) components of each Hedin vertex never enter $\Delta^r$, $P^r$, $W^r$, or $\Sigma$, and decouple completely.

:::{dropdown} Explicit calculation
Write out $\Delta^r = \overline{\gamma}^r \bullet W^r \bullet \gamma^r$ using the channel [connectors](two-particle-channels.md#connectors-and-identity-operators), substitute the $2\times 2$ decomposition of $W^r$, and use the symmetry of $\gamma_0^\kappa$:
\begin{align}
    \Delta^{\overline{ph},\, k_1 k_2 k_3 k_4} &= \overline{\gamma}^{\overline{ph},\, k_1 k_2 k_5 k_6}\, W^{\overline{ph},\, k_6 k_5 k_7 k_8}\, \gamma^{\overline{ph},\, k_8 k_7 k_3 k_4} \\
    &= \sum_{\kappa_1, \kappa_2} \left(\sum_{k_7, k_8} [\gamma_0^{\kappa_1}]_{k_8 k_7}\, \gamma^{\overline{ph},\, k_8 k_7 k_3 k_4}\right) W^{\overline{ph},\, \kappa_1 \kappa_2} \left(\sum_{k_5, k_6} [\gamma_0^{\kappa_2}]_{k_5 k_6}\, \overline{\gamma}^{\overline{ph},\, k_1 k_2 k_5 k_6}\right) \\
    &= \sum_{\kappa_1, \kappa_2} \gamma^{\overline{ph},\, \kappa_1;\, k_3 k_4}\, W^{\overline{ph},\, \kappa_1 \kappa_2}\, \overline{\gamma}^{\overline{ph},\, \kappa_2;\, k_1 k_2}\, .
\end{align}
The $pp$ contraction $\overline{\gamma}^{pp,\, k_1 k_5 k_3 k_6} W^{pp,\, k_6 k_7 k_5 k_8} \gamma^{pp,\, k_8 k_2 k_7 k_4}$ and the $ph$ contraction $\overline{\gamma}^{ph,\, k_5 k_2 k_3 k_6} W^{ph,\, k_8 k_5 k_6 k_7} \gamma^{ph,\, k_1 k_8 k_7 k_4}$ contract in the exact same way.

For the polarization $P^{\overline{ph}} = \gamma^{\overline{ph}} \circ \chi_0^{\overline{ph}} \circ \mathbf{1}^{\overline{ph}}$, the $16$-component contraction in the slot order needed by $F_0 \bullet P^{\overline{ph}} \bullet W^{\overline{ph}}$ is $P^{\overline{ph},\, k_6 k_5 k_8 k_7} = \int_\nu \gamma^{\overline{ph},\, k_6 k_5 a b}(\nu, \omega)\, [\chi_0^{\overline{ph}}]^{b a k_8 k_7}(\nu, \omega) = \int_\nu \gamma^{\overline{ph},\, k_6 k_5 a b}(\nu, \omega)\, G^{b k_7}(\nu)\, G^{k_8 a}(\nu + \omega)$. Projecting with $[\gamma_0^{\kappa_2}]_{k_8 k_7}$ and $[\gamma_0^{\kappa_1}]_{k_6 k_5}$ gives
\begin{align}
    P^{\overline{ph},\, \kappa_2 \kappa_1}(\omega) &= \int_\nu \sum_{a, b, k_7, k_8} \gamma^{\overline{ph},\, \kappa_1;\, a b}(\nu, \omega)\, G^{b k_7}(\nu)\, [\gamma_0^{\kappa_2}]_{k_7 k_8}\, G^{k_8 a}(\nu + \omega)
    = \int_\nu \operatorname{tr}\!\left[ \gamma^{\overline{ph},\, \kappa_1}(\nu, \omega)\, G(\nu)\, \gamma_0^{\kappa_2}\, G(\nu + \omega) \right]\, .
\end{align}
The $ph$ and $pp$ polarization traces follow identically from $P^{ph,\, k_8 k_5 k_6 k_7} = \zeta \int_\nu \gamma^{ph,\, a k_5 k_6 b} G^{b k_7}(\nu) G^{k_8 a}(\nu + \omega)$ and $P^{pp,\, k_6 k_8 k_5 k_7} = \frac{1}{2} \int_\nu \gamma^{pp,\, k_6 a k_5 b} G^{b k_7}(\nu) G^{a k_8}(-\nu - \omega)$. $\checkmark$
:::

For a causal propagator, every projected Hedin vertex obeys an exact *three-point causality zero*:
\begin{align}
    \gamma^{r,\, 1;\, 22}(\nu', \omega) &= 0\, , &
    \overline{\gamma}^{r,\, 1;\, 22}(\nu, \omega) &= 0 \qquad (r \in \{\overline{ph}, pp, ph\})\, .
\end{align}
The zero sits at $\kappa = 1$ (with both fermionic legs classical, $k = 2$) because in the contour coupling of a bosonic field $\phi^c$ to a fermion bilinear $n^c$,
\begin{align}
    \phi^- n^- - \phi^+ n^+ = \phi^2 n^1 + \phi^1 n^2\, ,
\end{align}
the quantum fermion bilinear $n^1$ ($\kappa = 1$) couples to the *classical* bosonic field $\phi^2$ (contracting with the $\kappa = 1$ side of $W^{r,\, \kappa_1 \kappa_2}$, which carries $W^K$ and $W^R$). Thus $\gamma^{r,\, 1;\, 22} = 0$ is the all-classical three-point vertex (classical boson plus two classical fermions), matching $[\gamma_0^1]_{22} = 0$, whereas $[\gamma_0^2]_{22} = 1/\sqrt{2} \neq 0$ is the tree-level quantum-boson, classical-fermion vertex. Together with $W^{r,\, 22} = 0$, this guarantees the four-point causality zero $\Delta^{r,\, 2222} = 0$, because every term in $\Delta^{r,\, 2222} = \sum_{\kappa_1, \kappa_2} \gamma^{r,\, \kappa_1;\, 22} W^{r,\, \kappa_1 \kappa_2} \overline{\gamma}^{r,\, \kappa_2;\, 22}$ vanishes either through $\gamma^{r,\, 1;\, 22} = \overline{\gamma}^{r,\, 1;\, 22} = 0$ or through $W^{r,\, 22} = 0$. In the $16$-component basis, this zero is the sum of the two slots carrying three classical indices and one quantum index on the bosonic leg pair:
\begin{align}
    \widetilde{\gamma}^{\overline{ph},\, 1;\, 22} &= \frac{1}{\sqrt{2}}\left(\widetilde{\gamma}^{\overline{ph},\, 1222} + \widetilde{\gamma}^{\overline{ph},\, 2122}\right) = 0\, , &
    \widetilde{\gamma}^{pp,\, 1;\, 22} &= \frac{1}{\sqrt{2}}\left(\widetilde{\gamma}^{pp,\, 1222} + \widetilde{\gamma}^{pp,\, 2212}\right) = 0\, , &
    \widetilde{\gamma}^{ph,\, 1;\, 22} &= \frac{1}{\sqrt{2}}\left(\widetilde{\gamma}^{ph,\, 2122} + \widetilde{\gamma}^{ph,\, 2212}\right) = 0\, .
\end{align}
Causality therefore eliminates one component from every projected Hedin vertex ($8 \to 7$).

(keldysh-conjugation-and-generic-symmetries)=
## Keldysh conjugation and generic symmetries

Beyond branch locality and causality, three exact symmetries hold for *any* Hermitian Hamiltonian with SU(2) spin invariance, both in and out of thermal equilibrium: *Keldysh conjugation*, *particle-hole pair exchange*, and *fermionic crossing* in the spin-singlet $pp$ channel. Throughout this section, $(\cdot)^\dagger$ denotes Hermitian conjugation in orbital space (reducing to complex conjugation $(\cdot)^*$ for a single orbital), and $(\cdot)^{\mathsf{T}}$ denotes matrix transposition.

(two-point-conjugation)=
### Two-point conjugation

Taking the complex conjugate of a contour-ordered expectation value reverses the contour ordering (exchanging the forward and backward branches, $-\leftrightarrow +$) and takes the Hermitian conjugate of the operator product (swapping $\overline{c} \leftrightarrow c$ and reversing their order). Because $D^{k | +} = (-1)^k D^{k | -}$, branch exchange multiplies each Keldysh-rotated field by $(-1)^k$: $c^k \mapsto (-1)^k c^k$. For the two-point propagator $G^{k_2 k_1}_{o_2 o_1}(\nu)$ (with orbital indices $o_1, o_2$, and for general statistics $\zeta = \pm 1$) and the self-energy $\Sigma^{k_1 k_2}_{o_1 o_2}(\nu)$, this yields
\begin{align}
    \left[G^{k_2 k_1}_{o_2 o_1}(\nu)\right]^* &= -(-1)^{k_1 + k_2}\, G^{k_1 k_2}_{o_1 o_2}(\nu)\, , &
    \left[\Sigma^{k_1 k_2}_{o_1 o_2}(\nu)\right]^* &= -(-1)^{k_1 + k_2}\, \Sigma^{k_2 k_1}_{o_2 o_1}(\nu)\, .
\end{align}
In components,
\begin{align}
    G^A(\nu) &= \left[G^R(\nu)\right]^\dagger\, , & G^K(\nu) &= -\left[G^K(\nu)\right]^\dagger\, , \\
    \Sigma^A(\nu) &= \left[\Sigma^R(\nu)\right]^\dagger\, , & \Sigma^K(\nu) &= -\left[\Sigma^K(\nu)\right]^\dagger\, .
\end{align}
For a single orbital, $G^K(\nu)$ and $\Sigma^K(\nu)$ are purely imaginary. Both $G$ and $\Sigma$ therefore carry only *two* independent Keldysh components: $R$ (complex) and $K$ (anti-Hermitian).

:::{dropdown} Explicit calculation
In contour indices, $G^{c_2 c_1}_{o_2 o_1}(t_2, t_1) = -i \langle \mathcal{T}_{\mathcal{C}} c^{c_2}_{o_2}(t_2)\, \overline{c}^{c_1}_{o_1}(t_1) \rangle$. Complex conjugation conjugates $-i \mapsto +i$, swaps the contour branches $c \mapsto \overline{c}_{\mathrm{br}}$ ($-\leftrightarrow +$) to turn anti-contour ordering back into contour ordering, and reverses the operators via $(c_{o_2}(t_2) \overline{c}_{o_1}(t_1))^\dagger = c_{o_1}(t_1) \overline{c}_{o_2}(t_2)$:
\begin{align}
    \left[G^{c_2 c_1}_{o_2 o_1}(t_2, t_1)\right]^* = +i \langle \mathcal{T}_{\mathcal{C}} c^{\overline{c}_1}_{o_1}(t_1)\, \overline{c}^{\overline{c}_2}_{o_2}(t_2) \rangle = -G^{\overline{c}_1 \overline{c}_2}_{o_1 o_2}(t_1, t_2)\, ,
\end{align}
where the minus sign comes from conjugating $-i$ (and holds for both $\zeta = \pm 1$, as is also verified directly from $[G^{<}(t_2, t_1)]^* = -G^{<}(t_1, t_2)$ and $[G^{>}(t_2, t_1)]^* = -G^{>}(t_1, t_2)$). Rotating with $D$ and using $D^{k | \overline{c}} = (-1)^k D^{k | c}$ gives
\begin{align}
    \left[G^{k_2 k_1}_{o_2 o_1}(t_2, t_1)\right]^* &= - \sum_{c_1, c_2} D^{k_2 c_2} D^{k_1 c_1}\, G^{\overline{c}_1 \overline{c}_2}_{o_1 o_2}(t_1, t_2)
    = -(-1)^{k_1 + k_2}\, G^{k_1 k_2}_{o_1 o_2}(t_1, t_2)\, .
\end{align}
In the steady state, $G(t_2, t_1) = G(t_2 - t_1)$, and transforming with the Vienna convention $G(\nu) = \int dt\, e^{i\nu t} G(t)$ sends $(e^{i\nu(t_2 - t_1)})^* = e^{i\nu(t_1 - t_2)}$, leaving $\nu$ (and, by the same cancellation on $e^{-i\mathbf{k}\cdot(\mathbf{r}_2 - \mathbf{r}_1)}$, the momentum $\mathbf{k}$) unchanged:
\begin{align}
    \left[G^{k_2 k_1}_{o_2 o_1}(\nu)\right]^* = -(-1)^{k_1 + k_2}\, G^{k_1 k_2}_{o_1 o_2}(\nu)\, .
\end{align}
Because the bare propagator obeys the same relation, the [Dyson equation](#dyson-equation) implies the identical relation for $\Sigma^{k_1 k_2}_{o_1 o_2}(\nu)$. $\checkmark$
:::

(four-point-conjugation)=
### Four-point conjugation in channel-native frequencies

Applying the same Hermitian conjugation to the four-point correlation function $G^{(4)}_{4321} = i \langle \mathcal{T}_{\mathcal{C}} c_4 c_2 \overline{c}_3 \overline{c}_1 \rangle$ reverses the contour branches (multiplying by $(-1)^{k_1 + k_2 + k_3 + k_4}$), reverses the operator product to $(c_4 c_2 \overline{c}_3 \overline{c}_1)^\dagger = c_1 c_3 \overline{c}_2 \overline{c}_4$ (exchanging legs $1 \leftrightarrow 4$ and $2 \leftrightarrow 3$), and conjugates the Fourier exponentials $(e^{\pm i\nu_j t_j})^* = e^{\mp i\nu_j t_j}$, sending
\begin{align}
    (\nu_1, \nu_2, \nu_3, \nu_4) \longmapsto (-\nu_4, -\nu_3, -\nu_2, -\nu_1) \qquad (1 \leftrightarrow 4,\ 2 \leftrightarrow 3)\, .
\end{align}
For any crossing-symmetric four-point object (such as $G^{(4)}$ or the full vertex $F$), composing this direct conjugation with double crossing $\mathcal{C}_{13}\mathcal{C}_{24}$ (exchanging $1 \leftrightarrow 3$ and $2 \leftrightarrow 4$, which introduces $\zeta^2 = +1$) gives the equivalent form exchanging each creation-annihilation pair $1 \leftrightarrow 2$ and $3 \leftrightarrow 4$:
\begin{align}
    (\nu_1, \nu_2, \nu_3, \nu_4) \longmapsto (-\nu_2, -\nu_1, -\nu_4, -\nu_3) \qquad (1 \leftrightarrow 2,\ 3 \leftrightarrow 4)\, .
\end{align}
For a *single-channel* object, which is not crossing symmetric by itself, double crossing $\mathcal{C}_{13}\mathcal{C}_{24}$ preserves the $pp$ channel (keeping $+\omega$) while acting as pair exchange (flipping $\omega \mapsto -\omega$) in $ph$ and $\overline{ph}$. Consequently, each channel has a *channel-preserving conjugation* that leaves its bosonic transfer frequency $+\omega$ unchanged and swaps its two bosonic leg pairs: the direct swap $(1 \leftrightarrow 4,\ 2 \leftrightarrow 3)$ in $\overline{ph}$ and $pp$, and the double-crossed swap $(1 \leftrightarrow 2,\ 3 \leftrightarrow 4)$ in $ph$ (and also in $pp$):

| Channel | Leg frequencies $(\nu_1, \nu_2, \nu_3, \nu_4)$ | Channel-preserving swap | Image leg frequencies | Action on $(\nu, \nu', \omega)$ |
|:--------|:-----------------------------------------------|:------------------------|:----------------------|:----------------------------------|
| $\overline{ph}$ | $(-\nu,\ \nu+\omega,\ -\nu'-\omega,\ \nu')$ | $1 \leftrightarrow 4,\ 2 \leftrightarrow 3$ | $(-\nu',\ \nu'+\omega,\ -\nu-\omega,\ \nu)$ | $(\nu, \nu', \omega) \mapsto (\nu', \nu,\ +\omega)$ |
| $pp$ | $(-\nu,\ -\nu'-\omega,\ \nu+\omega,\ \nu')$ | $1 \leftrightarrow 4,\ 2 \leftrightarrow 3$ | $(-\nu',\ -\nu-\omega,\ \nu'+\omega,\ \nu)$ | $(\nu, \nu', \omega) \mapsto (\nu', \nu,\ +\omega)$ |
| $pp$ (with $\mathcal{C}_{13}\mathcal{C}_{24}$) | $(-\nu,\ -\nu'-\omega,\ \nu+\omega,\ \nu')$ | $1 \leftrightarrow 2,\ 3 \leftrightarrow 4$ | $(\nu'+\omega,\ \nu,\ -\nu',\ -\nu-\omega)$ | $(\nu, \nu', \omega) \mapsto (-\nu'-\omega,\ -\nu-\omega,\ +\omega)$ |
| $ph$ | $(-\nu'-\omega,\ \nu+\omega,\ -\nu,\ \nu')$ | $1 \leftrightarrow 2,\ 3 \leftrightarrow 4$ | $(-\nu-\omega,\ \nu'+\omega,\ -\nu',\ \nu)$ | $(\nu, \nu', \omega) \mapsto (\nu', \nu,\ +\omega)$ |

In every channel, the channel-preserving conjugation sends $\omega \mapsto +\omega$ (and $\mathbf{q} \mapsto +\mathbf{q}$). Applying the *other* swap to $\overline{ph}$ ($1 \leftrightarrow 2,\ 3 \leftrightarrow 4$) or to $ph$ ($1 \leftrightarrow 4,\ 2 \leftrightarrow 3$) composes conjugation with pair exchange and yields $(\nu, \nu', \omega) \mapsto (\nu + \omega,\ \nu' + \omega,\ -\omega)$.

Tracking the overall sign in real-frequency perturbation theory fixes the sign for every four-point object:
- The real bare vertex $F_0^{k_1 k_2 k_3 k_4}$ is supported on odd $k_1 + k_2 + k_3 + k_4$, so $[F_0^{k_1 k_2 k_3 k_4}]^* = -(-1)^{k_1+k_2+k_3+k_4} F_0^{k_2 k_1 k_4 k_3} = -(-1)^{k_1+k_2+k_3+k_4} F_0^{k_4 k_3 k_2 k_1}$.
- Each loop integral conjugates as $(\int_\nu)^* = -\int_\nu$ (since $\int_\nu = \zeta i \int \frac{d\nu}{2\pi}$), while each pair of propagators contributes $[-(-1)^{k_a+k_b}][-(-1)^{k_c+k_d}] = +(-1)^{k_1+k_2+k_3+k_4}$.
- Therefore, every integrated bubble, polarization $P^r$, susceptibility $\chi^r$, screened interaction $W^r$, and four-point vertex ($F_0, F$) carries overall sign $-(-1)^{\sum k}$ under its channel-preserving conjugation.
- By contrast, every Hedin vertex $\gamma^r = \mathbf{1}^r + \mathbf{1}^r \circ \chi_0^r \circ T^r$ combines one loop integral ($-$), one bubble ($+$), and one vertex ($-$) to yield overall sign $+(-1)^{\sum k}$, matching its real unit $\mathbf{1}^r$: for instance, in $ph$, $[\gamma^{ph,\, k_1 k_2 k_3 k_4}(\nu', \omega)]^* = +(-1)^{k_1+k_2+k_3+k_4} \overline{\gamma}^{ph,\, k_2 k_1 k_4 k_3}(\nu', \omega)$, and in $\overline{ph}$, $[\gamma^{\overline{ph},\, k_1 k_2 k_3 k_4}(\nu', \omega)]^* = +(-1)^{k_1+k_2+k_3+k_4} \overline{\gamma}^{\overline{ph},\, k_4 k_3 k_2 k_1}(\nu', \omega)$.

(projected-bosonic-symmetries)=
### Projected bosonic symmetries

Because $(-1)^{k_a + k_b} = (-1)^\kappa$ on the support of $[\gamma_0^\kappa]_{k_a k_b}$, and because the channel-preserving conjugation swaps the two bosonic leg pairs while preserving $(\omega, \mathbf{q})$ in every channel, projecting the four-point conjugation law onto $\gamma_0^{\kappa_1}$ and $\gamma_0^{\kappa_2}$ yields the *exact same* conjugation law as for $G$ and $\Sigma$. For every projected $2\times 2$ bosonic object $X^r \in \{P^r, \chi^r, W^r, \widetilde{W}^r\}$ in every channel $r \in \{\overline{ph}, pp, ph\}$,
\begin{align}
    \left[X^{r,\, \kappa_1 \kappa_2}(\omega, \mathbf{q})\right]^\dagger = -(-1)^{\kappa_1 + \kappa_2}\, X^{r,\, \kappa_2 \kappa_1}(\omega, \mathbf{q})
    \quad \Longleftrightarrow \quad
    X^{r, A}(\omega, \mathbf{q}) = \left[X^{r, R}(\omega, \mathbf{q})\right]^\dagger\, , \qquad
    X^{r, K}(\omega, \mathbf{q}) = -\left[X^{r, K}(\omega, \mathbf{q})\right]^\dagger\, .
\end{align}
Every one-frequency bosonic object therefore has only *two* independent components: $R$ (complex) and $K$ (anti-Hermitian, i.e. purely imaginary for a single orbital).

In the two particle-hole channels ($r \in \{\overline{ph}, ph\}$, e.g. $x \in \{d, m\}$ in $ph$), *pair exchange* (swapping the two bosonic leg pairs via double crossing $\mathcal{C}_{13}\mathcal{C}_{24}$ and reversing $(\omega, \mathbf{q}) \to (-\omega, -\mathbf{q})$) is an additional exact, generic symmetry:
\begin{align}
    X^{r,\, \kappa_1 \kappa_2}(-\omega, -\mathbf{q}) = \left[X^{r,\, \kappa_2 \kappa_1}(\omega, \mathbf{q})\right]^{\mathsf{T}} \qquad (r \in \{\overline{ph}, ph\})\, .
\end{align}
Combining pair exchange with conjugation gives
\begin{align}
    X^{r, R}(-\omega, -\mathbf{q}) &= \left[X^{r, R}(\omega, \mathbf{q})\right]^*\, , &
    X^{r, K}(-\omega, -\mathbf{q}) &= \left[X^{r, K}(\omega, \mathbf{q})\right]^{\mathsf{T}} = -\left[X^{r, K}(\omega, \mathbf{q})\right]^*\, ,
\end{align}
where $(\cdot)^*$ is elementwise complex conjugation (no orbital transpose): for a single orbital, $\operatorname{Re} X^{r, R}$ is even, $\operatorname{Im} X^{r, R}$ is odd, and $\operatorname{Im} X^{r, K}$ is even under $(\omega, \mathbf{q}) \to (-\omega, -\mathbf{q})$. In the $pp$ channel, by contrast, $\omega$ is (up to sign) the total pair frequency, so $X^{pp}(-\omega, -\mathbf{q})$ is *not* related to $X^{pp}(\omega, \mathbf{q})$ away from particle-hole symmetry.

(projected-hedin-symmetries)=
### Projected Hedin-vertex symmetries

Projecting Keldysh conjugation, pair exchange, and fermionic crossing onto the eight-component Hedin vertices yields exact identities that hold identically for the decaying corrections $\widetilde{\gamma}^{r,\, \kappa}$ and $\widetilde{\overline{\gamma}}^{r,\, \kappa}$ (since $\gamma_0^\kappa$ is real, symmetric, and supported on $(-1)^{\kappa + k_a + k_b} = +1$). For a single-orbital SU(2)-symmetric system:

**1. Particle-hole channels ($ph$: $x \in \{d, m\}$, and $\overline{ph}$).**
In the $ph$ channel ($x \in \{d, m\}$):
- *Pair exchange* ($\mathcal{C}_{13}\mathcal{C}_{24}$) relates $\overline{\gamma}_x$ to $\gamma_x$ with an affine frequency shear:
  \begin{align}
      \overline{\gamma}_x^{\kappa;\, k_2 k_3}(\nu, \omega) = \gamma_x^{\kappa;\, k_3 k_2}(\nu + \omega, -\omega)\, .
  \end{align}
- *Keldysh conjugation* ($1 \leftrightarrow 2,\ 3 \leftrightarrow 4$) relates $\overline{\gamma}_x$ to $\gamma_x$ pointwise, with zero frequency shift:
  \begin{align}
      \overline{\gamma}_x^{\kappa;\, k_2 k_3}(\nu, \omega) = (-1)^{\kappa + k_2 + k_3}\, \left[\gamma_x^{\kappa;\, k_2 k_3}(\nu, \omega)\right]^*\, .
  \end{align}
- *Combining conjugation and pair exchange* gives a self-conjugation law on $\gamma_x$ alone:
  \begin{align}
      \left[\gamma_x^{\kappa;\, k_1 k_4}(\nu', \omega)\right]^* = (-1)^{\kappa + k_1 + k_4}\, \gamma_x^{\kappa;\, k_4 k_1}(\nu' + \omega, -\omega)\, .
  \end{align}

In the $\overline{ph}$ channel, both $\gamma^{\overline{ph},\, \kappa;\, k_3 k_4}$ and $\overline{\gamma}^{\overline{ph},\, \kappa;\, k_1 k_2}$ list their creation leg before their annihilation leg in vertex slot order (unlike $ph$, where $\overline{\gamma}_x^{\kappa;\, k_2 k_3}$ lists its annihilation leg first). As a result, the transposition of the two fermionic indices moves from pair exchange to conjugation, while the self-conjugation law on $\gamma^{\overline{ph}}$ takes the identical form:
\begin{align}
    \overline{\gamma}^{\overline{ph},\, \kappa;\, k_1 k_2}(\nu, \omega) &= \gamma^{\overline{ph},\, \kappa;\, k_1 k_2}(\nu + \omega, -\omega)
    = (-1)^{\kappa + k_1 + k_2}\, \left[\gamma^{\overline{ph},\, \kappa;\, k_2 k_1}(\nu, \omega)\right]^*\, , \\
    \left[\gamma^{\overline{ph},\, \kappa;\, k_3 k_4}(\nu', \omega)\right]^* &= (-1)^{\kappa + k_3 + k_4}\, \gamma^{\overline{ph},\, \kappa;\, k_4 k_3}(\nu' + \omega, -\omega)\, .
\end{align}

Together with the causality zero $\gamma_x^{1;\, 22} = 0$, self-conjugation determines the $(2, 1)$ entries from the $(1, 2)$ entries and constrains the three diagonal entries ($\gamma_x^{1;\, 11}, \gamma_x^{2;\, 11}, \gamma_x^{2;\, 22}$), reducing each particle-hole Hedin vertex from $8 \to 7 \to 5$ independent components ($\{\gamma_x^{1;\, 11}, \gamma_x^{1;\, 12}, \gamma_x^{2;\, 11}, \gamma_x^{2;\, 12}, \gamma_x^{2;\, 22}\}$) and eliminating $\overline{\gamma}_x$ completely.

**2. Particle-particle singlet channel ($pp$: $x = s$).**
- *Keldysh conjugation* (in the $1 \leftrightarrow 2,\ 3 \leftrightarrow 4$ form) maps $\overline{\gamma}_s$ onto $\gamma_s$, eliminating $\overline{\gamma}_s$ from the independent unknowns:
  \begin{align}
      \overline{\gamma}_s^{\kappa;\, k_1 k_3}(\nu, \omega) = (-1)^{\kappa + k_1 + k_3}\, \left[\gamma_s^{\kappa;\, k_1 k_3}(-\nu - \omega, \omega)\right]^*\, .
  \end{align}
- *Fermionic $2 \leftrightarrow 4$ crossing symmetry* (exact for any spin-singlet vertex by Pauli antisymmetry and SU(2) invariance, where exchanging the two outgoing legs multiplies by $\zeta = -1$ and reverses the singlet spin sign, leaving $+1$) maps $\gamma_s$ onto itself:
  \begin{align}
      \gamma_s^{\kappa;\, k_2 k_4}(\nu', \omega) = +\gamma_s^{\kappa;\, k_4 k_2}(-\nu' - \omega, \omega)\, .
  \end{align}
- *Combining conjugation and $2 \leftrightarrow 4$ crossing* (equivalently, applying the direct $1 \leftrightarrow 4,\ 2 \leftrightarrow 3$ conjugation directly) reconstructs $\overline{\gamma}_s$ from $\gamma_s$ pointwise, with zero frequency shift:
  \begin{align}
      \overline{\gamma}_s^{\kappa;\, k_1 k_3}(\nu, \omega) = (-1)^{\kappa + k_1 + k_3}\, \left[\gamma_s^{\kappa;\, k_3 k_1}(\nu, \omega)\right]^*\, .
  \end{align}

Together with $\gamma_s^{1;\, 22} = 0$, this reduces the $16$ projected components of $(\gamma_s, \overline{\gamma}_s)$ to the same $5$ independent components $\{\gamma_s^{1;\, 11}, \gamma_s^{1;\, 12}, \gamma_s^{2;\, 11}, \gamma_s^{2;\, 12}, \gamma_s^{2;\, 22}\}$, with $\gamma_s^{\kappa;\, 21}$ determined by $\gamma_s^{\kappa;\, 12}$ and the three diagonal entries even under $\nu' \mapsto -\nu' - \omega$.

The stage-by-stage reduction in independent Keldysh components across all one- and two-particle SBE objects is summarized below (taking the four distinct SBE Hedin vertices $\gamma_d, \gamma_m, \gamma_s, \overline{\gamma}_s$, since $\overline{\gamma}_d$ and $\overline{\gamma}_m$ are already fixed by $\gamma_d$ and $\gamma_m$):

| Object | Full Keldysh | $\gamma_0^{1,2}$ projected | $+$ Causality | $+$ Generic symmetries | Independent set |
|:-------|-------------:|---------------------------:|--------------:|-----------------------:|:----------------|
| $G(\nu)$, $\Sigma(\nu)$ (each) | $4$ | $4$ | $3$ | $2$ | $R$, $K$ (anti-Hermitian); $A = R^\dagger$ |
| $P_{d,m}, \chi_{d,m}, \widetilde{W}_{d,m}$ (each) | $16$ | $4$ | $3$ | $2$ | $R$, $K$ (anti-Hermitian); $A = R^\dagger$, $X^R(-\omega) = (X^R)^*$ |
| $P_s, \chi_s, \widetilde{W}_s$ (each) | $16$ | $4$ | $3$ | $2$ | $R$, $K$ (anti-Hermitian); $A = R^\dagger$ |
| $\gamma_d, \gamma_m, \gamma_s$ (each) | $16$ | $8$ | $7$ | $5$ | $\gamma^{1;\, 11}, \gamma^{1;\, 12}, \gamma^{2;\, 11}, \gamma^{2;\, 12}, \gamma^{2;\, 22}$ ($\gamma^{1;\, 22} = 0$) |
| $\overline{\gamma}_s$ | $16$ | $8$ | $7$ | $0$ | Pointwise conjugate of $\gamma_s$ (no frequency shift) |
| SBE Hedin total ($\gamma_d, \gamma_m, \gamma_s, \overline{\gamma}_s$) | $64$ | $32$ | $28$ | $15$ | $3 \times 5$ components ($9$ carry internal self-symmetry) |

:::{important} No assumption of thermal equilibrium or particle-hole symmetry
None of the reductions or symmetries in this section assume thermal equilibrium, particle-hole symmetry, or spatial inversion symmetry. They hold identically in non-equilibrium steady states (e.g. under a finite bias voltage), away from half filling, with gate voltages or next-nearest-neighbor hopping, and on lattices without inversion symmetry. Model- or state-specific relations such as the equilibrium fluctuation-dissipation theorem ($G^K(\nu) = \tanh(\nu / 2T)[G^R(\nu) - G^A(\nu)]$, $\chi^K(\omega) = \coth(\omega / 2T)[\chi^R(\omega) - \chi^A(\omega)]$) or particle-hole symmetry ($\nu \to -\nu$, and $\omega \to -\omega$ in the $pp$ channel) are additional constraints that hold only in those special regimes.
:::