Conservation equations
======================

The set of conservation equations is derived in terms of the mass
fraction distribution $\gamma_j(\phi)$ expressed as a function of the
Krumbein scale.

Conservation of mass flux of particles with size $\phi$ of the $j-$th
family
$$\frac{d}{ds}\left( \rho_{mix} \gamma_{j}(\phi) \pi r^2 U_{sc} \right) = -2 \pi r p w_{s,j}(\phi) \rho_{mix} \gamma_{j}(\phi)$$
Multiplying both sides of the equation by $\phi^i$ and integrating over
the size spectrum $[-\infty,+\infty]$, we obtain the following
conservation equations for the moments of the continuous distributions
$\gamma_j(\phi)$:
$$\frac{d}{ds}\left( \Pi_j^{(i)} \rho_{mix} U_{sc} r^2 \right) = -2 r p \rho_{mix} w_{s,j}^{(i)}\Pi_j^{(i)}$$
For $i=0$, the equations of conservation of the moments give the loss of
mass flux of the particles of the $j-$th family:
$$\frac{d}{ds}\left( x_{s,j} \rho_{mix} U_{sc} r^2 \right) = -2 r p \rho_{mix} w_{s,j}^{(0)}x_{s,j}$$
Mass conservation
$$\frac{d}{ds}\left( \rho_{mix} U_{sc} r^2 \right) = 2 r \rho_{atm} U_{\epsilon} -2 r p \rho_{mix} \sum\limits_{j} w_{s,j}^{(0)}\Pi_j^{(0)}$$
Horizontal momentum conservation $$\begin{array}{l}
\displaystyle\frac{d}{ds} \left( \rho_{mix} U_{sc} r^2 (u-U_{atm}) \right) = \\
\\
\displaystyle -r^2 \rho_{mix} w \frac{dU_{atm}}{dz} - 2 u p r  \rho_{mix}\sum\limits_{j} w_{s,j}^{(0)}\Pi_j^{(0)}
\end{array}$$ Vertical momentum conservation $$\begin{array}{l}
\displaystyle\frac{d}{ds} \left( \rho_{mix} U_{sc} r^2 w) \right) = \\
\\
\displaystyle g r^2 (\rho_{atm} - \rho_{mix}) - 2 w p r  \rho_{mix}\sum\limits_{j} w_{s,j}^{(0)}\Pi_j^{(0)}
\end{array}$$ Energy conservation $$\label{EQ:cons_energy_Folch2016}
\begin{array}{l}
\displaystyle\frac{d}{ds}  \left(\rho_{mix}U_{sc}r^2 E \right) = 2 r U_\epsilon \rho_{atm} \left(C_{atm} T_{atm} \left(1-w_{atm}\right) + w_{atm} \left(h_{wv0} - C_{wv} T_{atm}\right) + g z + \frac{1}{2} U_\epsilon^2 \right) \\
\\
\displaystyle - 2 T p r \rho_{mix} \sum\limits_{j} \left[ C_{s,j} w_{s,j} \right]^{(0)} \Pi_j^{(0)}
\\
\displaystyle 
\end{array}$$ Total Energy $$\label{EQ:cons_energy_Folch2016}
\begin{array}{l}
\displaystyle E = H + g z + \frac{1}{2}  U_{sc}^2
\displaystyle 
\end{array}$$ Entalpy $$\label{EQ:cons_energy_Folch2016}
\begin{array}{l}
\displaystyle H = x_{da}C_{atm}T + x_{s}C_{s}T+x_{wv}\left(h_{wv0}+C_{wv}\left(T-T_{ref}\right)\right)\\
\\
+x_{lw}\left(h_{lw0}+C_{lw}\left(T-T_{ref}\right)\right)+x_{i}C_{i}T+x_{vg}C_{vg}T\\
\displaystyle 
\end{array}$$ Equations for entrained dry air $$\label{EQ:dry_air}
\begin{array}{r}
\displaystyle\frac{d}{ds} \left(\rho_{mix}x_{da}U_{sc}r^2\right) = 2 r \rho_{atm} U_\epsilon (1 - w_{atm})
\end{array}$$ Equations for water $$\label{EQ:dry_air}
\begin{array}{r}
\displaystyle\frac{d}{ds} \left(\rho_{mix}x_{w}U_{sc}r^2\right) = 2 r \rho_{atm} U_\epsilon w_{atm}
\end{array}$$ Equations for additional volcanic gases
$$\label{EQ:cons_volc_gas_flux}
\begin{array}{r}
\displaystyle\frac{d}{ds} \left(\sum\limits_{k}\rho_{mix}x_{k}U_{sc}r^2\right) = 0
\end{array}$$
