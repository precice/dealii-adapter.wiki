<!---
Latex Code for the equations
\begin{align*}\tag{1.1}
\begin{cases}
\rho \ddot{\mathbf{u}} &= \nabla \cdot \boldsymbol{\sigma}+\mathbf{b} \\
\boldsymbol{\sigma} &= \mathbf{C} : \boldsymbol{\varepsilon} \\
\boldsymbol{\varepsilon} &= \frac{1}{2}\left(\nabla \mathbf{u}+\left(\nabla\mathbf{u}\right)^T\right)
\end{cases}
\end{align*}

\begin{align*}\tag{1.2}
\mathbf{u} &= \mathbf{0} \quad \text{on} \; \Gamma_u\\
\boldsymbol{\sigma}\cdot \mathbf{n} &= \hat{\mathbf{t}} \quad \: \text{on} \; \Gamma_\sigma
\end{align*}

\begin{align*}\tag{1.3}
\mathbf{u}(\mathbf{x}, t_0) &= \mathbf{0} \quad \text{in}\;\Omega\\
\dot{\mathbf{u}}(\mathbf{x}, t_0) &= \mathbf{0} \quad \text{in}\;\Omega
\end{align*}

\begin{equation}\tag{1.4}
\mathbf{C} = 2\mu \mathbf{I}+\lambda\mathbf{1}\otimes \mathbf{1} 
\end{equation}

\begin{align*}\tag{1.5}
 \int_\Omega \delta\mathbf{u}\cdot \rho \ddot{\mathbf{u}} \;\textrm{d} \Omega = & -\int_\Omega \delta\nabla\mathbf{u}:\mathbf{C}:\frac{1}{2}\left(\nabla \mathbf{u}+\left(\nabla
\mathbf{u}\right)^T\right)\;\textrm{d}\Omega  \\ &+ \int_\Omega \delta\mathbf{u}\cdot \mathbf{b} \;\textrm{d} \Omega \: + \int_{\Gamma_\sigma} \delta \mathbf{u} \cdot \hat{\mathbf{t}} \; \textrm{d} \Gamma
\end{align*}

\begin{align*}\tag{2.1}
\begin{cases}
\quad \dot{\mathbf{D}}(t) =& \mathbf{V}(t) \\
\mathbf{M}\dot{\mathbf{V}}(t)  =& - \mathbf{K}\mathbf{D}(t)+\mathbf{F}(t)
\end{cases}
\end{align*}
\begin{align*}\tag{2.2}
\begin{cases}
\quad \frac{\mathbf{D}_{n+1}-\mathbf{D}_n}{\Delta t} =& \theta \mathbf{V}_{n+1}+(1-\theta)\mathbf{V}_n \\
\mathbf{M}\frac{\mathbf{V}_{n+1}-\mathbf{V}_n}{\Delta t}  =& \theta\left(- \mathbf{K}\mathbf{D}_{n+1}+\mathbf{F}_{n+1}\right)+(1-\theta)\left(- \mathbf{K}\mathbf{D}_{n}+\mathbf{F}_{n}\right)
\end{cases}
\end{align*}

\begin{align*}\tag{2.3}
\begin{cases}
\qquad\qquad\qquad\; \: \mathbf{D}_{n+1}=&\mathbf{D}_n+\theta \Delta t \mathbf{V}_{n+1} + (1-\theta)\mathbf{V}_n\\
\left(\mathbf{M}+\theta^2 \Delta t^2\mathbf{K}\right) \mathbf{V}_{n+1}=&\left(\mathbf{M}- \theta(1-\theta\right)\Delta t^2\mathbf{K}) \mathbf{V}_n - \Delta t \mathbf{K} \mathbf{D}_n\\
&+ (1-\theta) \Delta t \mathbf{F}_n+  \theta \Delta t \mathbf{F}_{n+1}
\end{cases}
\end{align*}
-->

We moved all the pages from this wiki to the [preCICE website](https://www.precice.org/adapter-dealii-solver-details.html).