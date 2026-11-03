# Frequency parametrizations

:::{note}
The following section also applies to the momentum dependence of one- and two-particle quantities. For concreteness and ease of notation, we focus on frequency parametrizations here. For momentum parametrizations, simply replace all frequency variables $\nu$, $\nu'$, and $\omega$ by momentum variables $\mathbf{k}$, $\mathbf{k}'$, and $\mathbf{q}$, respectively.
:::

In thermal equilibrium, energy conservation implies that all $n$-point functions only depend on $n-1$ frequencies independently. For example, the two-particle vertex depends on only three independent frequency arguments. There are (quite literally!) infinitely many ways to choose these three frequencies, and different choices are more or less convenient depending on the context. 

The first decision to make lies already in the definition of the Fourier transform from imaginary time to Matsubara frequency space: One can decide to either assign the same sign to all frequencies of an $n$-point function or to choose different signs for incoming and outgoing particles.

Here, we choose the first option. Starting with the two-point Green's function in imaginary time (and suppressing all further dependencies for the sake of clarity), we have
\begin{align}
    G(\nu_2, \nu_1) &= \int_0^\beta d\tau_2 d\tau_1 \, e^{i\nu_2 \tau_2} e^{i\nu_1 \tau_1} G(\tau_2, \tau_1)\, .
\end{align}
(Imaginary) time-translation invariance then implies that $G$ only depends on the difference $\tau_2 - \tau_1$, which in (Matsubara) frequency space translates to a delta function enforcing $\nu_2 + \nu_1 = 0$. Thus, we can write
\begin{align}
    G(\nu_2, \nu_1) &\equiv G(\nu_2) \delta(\nu_2 + \nu_1)\, , & G(\nu) &= \int_0^\beta d\tau \, e^{i\nu \tau} G(\tau)\, ,
\end{align}
with $G(\tau) \equiv G(\tau_2 = \tau, \tau_1 = 0)$. Vertex functions are transformed with the opposite sign, as explained in the box on [correlation and vertex functions](#correlation-vs-vertex-sign) below.

::::{note}
- The explicit form of the $\delta$-function in the expression above depends on the formalism used. In the finite-temperature Matsubara formalism, it is a Kronecker delta $\beta \delta_{\nu_2, -\nu_1}$, also carrying one factor of inverse temperature $\beta$ for proper normalization (remember that each Matsubara sum comes with a factor $1/\beta$). In the zero-temperature Matsubara formalism and in the real-frequency Keldysh formalism, it is a Dirac delta $2\pi \delta(\nu_2 + \nu_1)$, including a factor of $2\pi$.

- Likewise, when we write down frequency integrations further below, we will denote them as $\int_\nu$ and deliberately leave open whether this represents a Matsubara sum or a real-frequency integral. In the finite temperature Matsubara formalism, this then corresponds to $\frac{1}{\beta} \sum_\nu$ while in the zero-temperature Matsubara formalism it corresponds to $\int \frac{d\nu}{2\pi}$. When the frequency integration is done as part of a loop or bubble contraction in the Keldysh formalism, the normalization factor will furthermore include a factor of $\zeta i$, i.e. for fermions, $\int_\nu = \int \frac{d\nu}{2\pi i}$.

- The sign of the exponential in the Fourier transform of correlation functions is chosen such that the dynamical part of the Matsubara propagator has the canonical sign. I.e., for a Hamiltonian without a quadratic term, the bare propagator will read $G_0(\nu_2,\nu_1) = \frac{1}{i\nu_2} \delta(\nu_2 + \nu_1)$.

:::{dropdown} Explicit calculation
Let's show this explicitly in the finite-temperature Matsubara formalism. In this scenario, the bare action reads
\begin{align}
    S_0 &= \int_0^\beta d\tau\, \overline{c}(\tau) \partial_\tau c(\tau) = \int_0^\beta d\tau_1 d\tau_2\, \delta(\tau_1 - \tau_2) \, \overline{c}(\tau_1) \partial_{\tau_2} c(\tau_2) \\
    &= - \int_0^\beta d\tau_1 d\tau_2\, \overline{c}(\tau_1) G_0^{-1}(\tau_1, \tau_2) c(\tau_2)\, ,
\end{align}
and hence $G_0^{-1}(\tau_1, \tau_2) = - \delta(\tau_1 - \tau_2) \partial_{\tau_2}$. Being a kernel of the action, $G_0^{-1}$ is a vertex function and is transformed with $e^{-i\nu\tau}$ on both legs, which leads to
\begin{align}
G_0^{-1}(\nu_1,\nu_2) &= \int_0^\beta d\tau_1 d\tau_2\, e^{-i\nu_1\tau_1} G_0^{-1}(\tau_1, \tau_2) e^{-i\nu_2\tau_2} \\
&= - \int_0^\beta d\tau_1 d\tau_2\,  \delta(\tau_1 - \tau_2) e^{-i\nu_1\tau_1} (-i\nu_2) e^{-i\nu_2\tau_2} \\
&= i\nu_2  \int_0^\beta d\tau_1 e^{-i(\nu_1 + \nu_2) \tau_1} = i\nu_2\, \beta \delta_{\nu_1, -\nu_2}\, .
\end{align}
The bare propagator, a correlation function, is transformed with $e^{i\nu\tau}$ on both legs. The two contracted legs in $\int_0^\beta d\tau_2\, G_0^{-1}(\tau_1, \tau_2)\, G_0(\tau_2, \tau_3) = \delta(\tau_1 - \tau_3)$ are therefore transformed with opposite exponentials, so that the contraction carries the same frequency label on both of them, while the right-hand side, transformed with $e^{-i\nu_1\tau_1}$ and $e^{i\nu_3\tau_3}$, becomes $\beta\delta_{\nu_1, \nu_3}$. The bare propagator must therefore fulfill
\begin{align}
    \frac{1}{\beta} \sum_{\nu_2} G_0^{-1}(\nu_1, \nu_2) G_0(\nu_2, \nu_3) = \beta \delta_{\nu_1, \nu_3}\, ,
\end{align}
and will hence read
\begin{align}
    \boxed{G_0(\nu_2, \nu_1) = \frac{1}{i\nu_2} \, \beta \delta_{\nu_2, -\nu_1}}\, ,
\end{align}
which is readily confirmed,
\begin{align}
    \frac{1}{\beta} \sum_{\nu_2} \left( i\nu_2\, \beta \delta_{\nu_1, -\nu_2} \right) \left(\frac{1}{i\nu_2} \, \beta \delta_{\nu_2, -\nu_3}\right) = \beta \delta_{\nu_1, \nu_3}\, . \ \checkmark
\end{align}
The same result follows from transforming the propagator directly. For fermions and $H = 0$, the single level is half filled, so that $G_0(\tau) = -\langle c(\tau) \overline{c}(0) \rangle = -\frac{1}{2}$ for $0 < \tau < \beta$ and
\begin{align}
    G_0(\nu) = -\frac{1}{2} \int_0^\beta d\tau \, e^{i\nu \tau} = -\frac{1}{2}\, \frac{e^{i\nu\beta} - 1}{i\nu} = \frac{1}{i\nu}\, ,
\end{align}
using $e^{i\nu\beta} = -1$ for fermionic Matsubara frequencies. The opposite exponential would instead give $1/(-i\nu)$. $\checkmark$
:::

- For momenta, the opposite sign is used in the exponential: correlation functions are transformed with $e^{-i\mathbf{k}\cdot\mathbf{r}}$ and vertex functions with $e^{i\mathbf{k}\cdot\mathbf{r}}$ on every leg, consistent with the field expansion in the [Hubbard model example](starting_point.md#example-hubbard-model). The bare propagator of a lattice model then reads $G_0(\nu_2, \mathbf{k}_2; \nu_1, \mathbf{k}_1) = G_0(\nu_2, \mathbf{k}_2)\, \delta(\nu_2 + \nu_1)\, \delta(\mathbf{k}_2 + \mathbf{k}_1)$ with $G_0(\nu, \mathbf{k}) = 1/(i\nu - \varepsilon_{\mathbf{k}})$, so that both arguments of $G_0(\nu, \mathbf{k})$ refer to its annihilation leg.

- In the real-frequency Keldysh formalism, the same signs are used with $\tau \rightarrow t$ and $\int_0^\beta d\tau \rightarrow \int dt$. In particular, $G(\nu) = \int dt \, e^{i\nu t} G(t)$ with $t = t_2 - t_1$. The retarded propagator of the section on the [Keldysh formalism](keldysh_formalism.md#keldysh-propagator) vanishes for $t < 0$, so that $G^R(\nu)$ is analytic in the upper half of the complex $\nu$ plane, and it follows from the Matsubara propagator by the analytic continuation $i\nu \rightarrow \nu + i0^+$.
::::

The Fourier transform of the two-particle vertex reads
\begin{align}
    F(\nu_1, \nu_2, \nu_3, \nu_4) = \int_0^\beta d\tau_1 d\tau_2 d\tau_3 d\tau_4 \, &e^{-i\nu_1 \tau_1} e^{-i\nu_2 \tau_2} e^{-i\nu_3 \tau_3} e^{-i\nu_4 \tau_4} F(\tau_1, \tau_2, \tau_3, \tau_4) \, ,
\end{align}
with energy conservation implying $\nu_1 + \nu_2 + \nu_3 + \nu_4 = 0$. Thus, we have $F(\nu_1, \nu_2, \nu_3, \nu_4) \sim \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)$ and three independent frequency arguments suffice to parametrize the vertex.

(correlation-vs-vertex-sign)=
:::{important} Correlation functions and vertex functions carry opposite exponentials
Within each object, all legs carry the same sign, but the sign differs between two classes of objects:
- *correlation functions*, i.e. expectation values of fields such as $G$ and $G^{(4)}$, and the bubbles $\chi_0$ built from propagators, are transformed with $e^{i\nu\tau}$ on every leg;
- *vertex functions*, i.e. kernels of the action and amputated objects such as $G_0^{-1}$, $\Sigma$, $F_0$ and $F$, are transformed with $e^{-i\nu\tau}$ on every leg.

Both follow from expanding the fields as $c(\tau) = \frac{1}{\beta}\sum_\nu c(\nu)\, e^{-i\nu\tau}$ and $\overline{c}(\tau) = \frac{1}{\beta}\sum_\nu \overline{c}(\nu)\, e^{-i\nu\tau}$, as in the [Hubbard model example](starting_point.md#example-hubbard-model). A correlation function inherits the transform $c(\nu) = \int_0^\beta d\tau\, e^{i\nu\tau} c(\tau)$ of the fields it is built from, while a kernel that is contracted with the fields in the action picks up the opposite sign. This is the frequency counterpart of the reversed order of indices in correlation and vertex functions noted in the section on [basic definitions](basic_definitions.md#four-point-correlation-function).

The practical consequence concerns contractions. If the two contracted legs are transformed with opposite exponentials, $\int_0^\beta d\tau\, A(\ldots, \tau)\, B(\tau, \ldots)$ becomes $\int_\nu A(\ldots, \nu)\, B(\nu, \ldots)$, with the *same* frequency label on both legs. If they are transformed with the same exponential, the labels are opposite, $\int_\nu A(\ldots, \nu)\, B(-\nu, \ldots)$. Every diagrammatic expression on these pages contracts a propagator leg with a vertex leg, so that the frequency labels can be read off the multi-index expressions directly. The only exceptions are the bare connector $A \circ B$ and the identity operators $\mathbb{1}^r$ of the section on [two-particle channels](two-particle-channels.md#connectors-and-identity-operators), which contract two vertex legs. In the channel-native parametrizations below, they read $\int_{\nu''} A(\nu, \nu'', \omega)\, B(\nu'', \nu', \omega)$ and $\mathbb{1}^r(\nu, \nu', \omega) = \delta(\nu - \nu')$, which already accounts for the opposite labels.
:::

:::{warning}
This choice for defining the Fourier transform is the common one used in the Vienna convention. In the Munich convention, one would instead define 
\begin{align}
    G(\nu_2, \nu_1) &= \int_0^\beta d\tau_2 d\tau_1 \, e^{i\nu_2 \tau_2} e^{-i\nu_1 \tau_1} G(\tau_2, \tau_1) \\
    F(\nu_1, \nu_2, \nu_3, \nu_4) &= \int_0^\beta d\tau_1 d\tau_2 d\tau_3 d\tau_4 \, e^{i\nu_1 \tau_1} e^{-i\nu_2 \tau_2} e^{i\nu_3 \tau_3} e^{-i\nu_4 \tau_4} F(\tau_1, \tau_2, \tau_3, \tau_4) \, .
\end{align}
Remember that the role of incoming and outgoing frequencies is interchanged between correlation functions and vertices. With this definition, energy conservation implies $\nu_1 = \nu_2$ for two-point functions and $\nu_1 + \nu_3 = \nu_2 + \nu_4$ for the two-particle vertex.

Comparing with the transforms used here, both conventions treat the even (annihilation) legs in the same way and differ only on the odd (creation) legs: a frequency $\nu_i$ on an odd leg here corresponds to $-\nu_i$ on the same leg in the Munich convention, for correlation functions and vertex functions alike. In particular, the propagator $G(\nu)$ is the same function in both conventions.

This difference in convention then propagates to all subsequent definitions of frequency parametrizations.
:::

The next choice to make is which three frequencies to use as independent variables. Here, it is common to choose linear combinations of the four original frequencies that reflect the physical processes occurring in the three different [two-particle channels](two-particle-channels.md) ($\overline{ph}$, $pp$, $ph$), meaning that two particles with energy $\nu$ and $\nu'$, respectively, scatter, thereby exchanging an energy transfer $\omega$. This process is different in the three channels, leading to different definitions of $\nu$, $\nu'$, and $\omega$ in each case. 

One natural choice for these channel-native frequency parametrizations (consistent with a large part of the Vienna community) is given by

\begin{align}
    \overline{ph}: \ \nu_1 &= -\nu &\ pp:\ \nu_1 &= -\nu &\ ph:\ \nu_1 &= -\nu'-\omega \\
    \nu_2 &= \nu + \omega &\ \nu_2 &= -\nu' - \omega &\ \nu_2 &= \nu + \omega \\
    \nu_3 &= -\nu' - \omega &\ \nu_3 &= \nu + \omega &\ \nu_3 &= -\nu \\
    \nu_4 &= \nu' &\ \nu_4 &= \nu' &\ \nu_4 &= \nu' \, .
\end{align}
The parametrizations are identical for the $\overline{ph}$ and $ph$ channels, up to the exchange of $\nu_1 \leftrightarrow \nu_3$, consistent with crossing symmetry.


This parametrization is illustrated in the following diagram:

:::{image} diagrams/frequency_parametrization.png
:height: 150px
:::

We can thus parametrize the vertex in each channel as
\begin{align}
    F(\nu_1, \nu_2, \nu_3, \nu_4) &\equiv F^{\overline{ph}}(\nu, \nu', \omega) = F^{\overline{ph}}(-\nu_1, \nu_4, \nu_1 + \nu_2) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \\
    &\equiv F^{pp}(\nu, \nu', \omega) = F^{pp}(-\nu_1, \nu_4, \nu_1 + \nu_3) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \\
    &\equiv F^{ph}(\nu, \nu', \omega) = F^{ph}(-\nu_3, \nu_4, \nu_3 + \nu_2) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)\, .
\end{align}

:::{warning}
Beware that the superscript indicating the channel parametrization is often not written explicitly. Which channel parametrization is used must then be inferred from the context.
:::

:::{danger} To do
Make a note about symmetric frequency parametrizations.
:::
Another main benefit of these *channel-native* frequency parametrizations is that only two instead of all three frequencies enter the bubble $\chi_0$ when connecting two vertices parametrized in the respective channel. To see this, we define the frequency parametrization of the bubble from the section on [two-particle channels](two-particle-channels.md) as
\begin{align}
    [\chi_0]_{4321}(\nu_a, \nu_b) &= G_{41}(\nu_a) G_{23}(\nu_b) \, ,
\end{align}
where the indices in the subscripts now denote all dependencies other than frequency. In the three channels, we define
\begin{align}
    [\chi_0^{\overline{ph}}]_{4321}(\nu, \omega) &= [\chi_0]_{4321}(\nu, \nu + \omega) \\
    [\chi_0^{pp}]_{4321}(\nu, \omega) &= \frac{1}{2} [\chi_0]_{4321}(\nu, -\nu - \omega) \\
    [\chi_0^{ph}]_{4321}(\nu, \omega) &= \zeta [\chi_0]_{2341}(\nu, \nu + \omega)\, .
\end{align}

We furthermore define the filled connector symbol $\bullet$ in the same way as the connector $\circ$ in the section on [two-particle channels](two-particle-channels.md), but now denoting contractions across all dependencies *except* frequency. Then, we can write down the bubble contractions in each channel $r$ in a unified way as
\begin{align}
    [A \circ \chi_0^r \circ B](\nu, \nu', \omega) &= \int_{\nu''} A(\nu, \nu'', \omega) \bullet \chi_0^r(\nu'', \omega) \bullet B(\nu'', \nu', \omega) \, ,
\end{align}
where $A$ and $B$ are two generic four-point objects parametrized in the way native to channel $r$.

:::{dropdown} Explicit calculations
In the $\overline{ph}$ channel we have
\begin{align}
[A \circ \chi_0^{\overline{ph}} \circ B](\nu_1, \nu_2, \nu_3, \nu_4) &= [A \circ \chi_0^{\overline{ph}} \circ B](-\nu_1, \nu_4, \nu_1 + \nu_2) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \\
&= \int_{\substack{\nu_5,\nu_6 \\ \nu_7,\nu_8}} A(\nu_1, \nu_2, \nu_5, \nu_6) G(\nu_6, \nu_7) G(\nu_8, \nu_5) B(\nu_7, \nu_8, \nu_3, \nu_4) \\
&= \int_{\nu_6, \nu_8} A(\nu_1, \nu_2, -\nu_8, \nu_6) G(\nu_6) G(\nu_8) B(-\nu_6, \nu_8, \nu_3, \nu_4) \\
&= \int_{\nu_6, \nu_8} A(-\nu_1, \nu_6, \nu_1 + \nu_2) \delta(\nu_1 + \nu_2 - \nu_8 + \nu_6) G(\nu_6) G(\nu_8) B(\nu_6, \nu_4, \nu_8 - \nu_6) \delta(-\nu_6 + \nu_8 + \nu_3 + \nu_4) \\
&= \int_{\nu_6} A(-\nu_1, \nu_6, \nu_1 + \nu_2)  G(\nu_6) G(\nu_6 + \nu_1 + \nu_2) B(\nu_6, \nu_4, \nu_1 + \nu_2) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)\, ,
\end{align}
where we used that $\int_{\nu_8} \delta(\nu_1 + \nu_2 - \nu_8 + \nu_6) \delta(-\nu_6 + \nu_8 + \nu_3 + \nu_4) =  \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)$, setting $\nu_8 = \nu_6 + \nu_1 + \nu_2$. Identifying $\nu = -\nu_1$, $\nu' = \nu_4$, and $\omega = \nu_1 + \nu_2$ in the $\overline{ph}$ channel and renaming $\nu_6 \rightarrow \nu''$ we thus find
\begin{align}
[A \circ \chi_0^{\overline{ph}} \circ B](\nu, \nu', \omega) &= \int_{\nu''} A(\nu, \nu'', \omega) G(\nu'') G(\nu'' + \omega) B(\nu'', \nu', \omega) \, .
\end{align}

In the $pp$ channel, we have
\begin{align}
[A \circ \chi_0^{pp} \circ B](\nu_1, \nu_2, \nu_3, \nu_4) &= [A \circ \chi_0^{pp} \circ B](-\nu_1, \nu_4, \nu_1 + \nu_3) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \\
&= \frac{1}{2} \int_{\substack{\nu_5,\nu_6 \\ \nu_7,\nu_8}} A(\nu_1, \nu_5, \nu_3, \nu_6) G(\nu_6, \nu_7) G(\nu_5, \nu_8) B(\nu_7, \nu_2, \nu_8, \nu_4) \\
&= \frac{1}{2} \int_{\nu_5,\nu_6} A(\nu_1, \nu_5, \nu_3, \nu_6) G(\nu_6) G(\nu_5) B(-\nu_6, \nu_2, -\nu_5, \nu_4) \\
&= \frac{1}{2} \int_{\nu_5,\nu_6} A(-\nu_1, \nu_6, \nu_1 + \nu_3)\delta(\nu_1 + \nu_5 + \nu_3 + \nu_6) G(\nu_6) G(\nu_5) B(\nu_6, \nu_4, -\nu_5 - \nu_6) \delta(-\nu_6 + \nu_2 - \nu_5 + \nu_4) \\
&= \frac{1}{2} \int_{\nu_6} A(-\nu_1, \nu_6, \nu_1 + \nu_3) G(\nu_6) G(-\nu_6 - \nu_1 - \nu_3) B(\nu_6, \nu_4, \nu_1 + \nu_3) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \, ,
\end{align}
where we used that $\int_{\nu_5} \delta(\nu_1 + \nu_5 + \nu_3 + \nu_6) \delta(-\nu_6 + \nu_2 - \nu_5 + \nu_4) =  \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)$, setting $\nu_5 = -\nu_6 - \nu_1 - \nu_3$. Identifying $\nu = -\nu_1$, $\nu' = \nu_4$, and $\omega = \nu_1 + \nu_3$ in the $pp$ channel and renaming $\nu_6 \rightarrow \nu''$ we thus find
\begin{align}
[A \circ \chi_0^{pp} \circ B](\nu, \nu', \omega) &= \frac{1}{2} \int_{\nu''} A(\nu, \nu'', \omega) G(\nu'') G(-\nu'' - \omega) B(\nu'', \nu', \omega) \, .
\end{align}

In the $ph$ channel, we have
\begin{align}
[A \circ \chi_0^{ph} \circ B](\nu_1, \nu_2, \nu_3, \nu_4) &= [A \circ \chi_0^{ph} \circ B](-\nu_3, \nu_4, \nu_3 + \nu_2) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \\
&= \zeta \int_{\substack{\nu_5,\nu_6 \\ \nu_7,\nu_8}} A(\nu_5, \nu_2, \nu_3, \nu_6) G(\nu_6, \nu_7) G(\nu_8, \nu_5) B(\nu_1, \nu_8, \nu_7, \nu_4) \\
&= \zeta \int_{\nu_6,\nu_8} A(-\nu_8, \nu_2, \nu_3, \nu_6) G(\nu_6) G(\nu_8) B(\nu_1, \nu_8, -\nu_6, \nu_4) \\ 
&= \zeta \int_{\nu_6,\nu_8} A(-\nu_3, \nu_6, \nu_2 + \nu_3) \delta(-\nu_8 + \nu_2 + \nu_3 + \nu_6) G(\nu_6) G(\nu_8) B(\nu_6, \nu_4, \nu_8 - \nu_6) \delta(\nu_1 + \nu_8 - \nu_6 + \nu_4) \\
&= \zeta \int_{\nu_6} A(-\nu_3, \nu_6, \nu_2 + \nu_3) G(\nu_6) G(\nu_6 + \nu_2 + \nu_3) B(\nu_6, \nu_4, \nu_2 + \nu_3) \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4) \, ,
\end{align}
where we used that $\int_{\nu_8} \delta(-\nu_8 + \nu_2 + \nu_3 + \nu_6) \delta(\nu_1 + \nu_8 - \nu_6 + \nu_4) =  \delta(\nu_1 + \nu_2 + \nu_3 + \nu_4)$, setting $\nu_8 = \nu_6 + \nu_2 + \nu_3$. Identifying $\nu = -\nu_3$, $\nu' = \nu_4$, and $\omega = \nu_2 + \nu_3$ in the $ph$ channel and renaming $\nu_6 \rightarrow \nu''$ we thus find
\begin{align}
[A \circ \chi_0^{ph} \circ B](\nu, \nu', \omega) &= \zeta \int_{\nu''} A(\nu, \nu'', \omega) G(\nu'') G(\nu'' + \omega) B(\nu'', \nu', \omega) \, .
\end{align}

These are indeed the correct expressions for the bubble contractions in the respective channel-native frequency parametrizations. $\checkmark$
:::
