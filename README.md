# Field-Theoretic LQR Simulator

As a personal project motivated by taking Cooper Union's Boundary Value Problems (BVP) course (MA401, Prof. Robert Smyth), field-theoretic optimal control was applied to drive a continuous field (e.g., a heat profile) toward a desired configuration via an admissible control input. I've included my own notes on the subject in the attached files.

As an example, the one-dimensional heat profile of an object was considered and modeled by the heat diffusion equation, which is a linear PDE. To drive the heat profile toward a target state, an external heat flux is applied according to a predetermined spatial distribution. By optimally choosing the external heat flux at each instant—assuming the system is controllable—the desired state is achieved.

## Problem Setup & Parameters

* $u(x,t)$ — Heat profile
* $v(t)$ — External heat flux (control input)
* $B(x)$ — Spatial distribution of the actuator
* $\kappa = 0.1$ — Thermal diffusivity
* $L = 1.0$ — Total domain length
* $u_0(x) = 0.8\sin\left(\frac{\pi x}{L}\right) + 0.4\sin\left(\frac{6\pi x}{L}\right) - 0.2\sin\left(\frac{5\pi x}{L}\right)$ — Initial heat profile
* $u_{\text{target}}(x) = 0.5\sin^2\left(\frac{2\pi x}{L}\right) + (L-x)x$ — Target heat profile
* $Q = 1$ — State penalization gain
* $R = 1$ — Control penalization gain

## Boundary Value Problem (BVP)

$$
\begin{aligned}
&\frac{\partial u}{\partial t}(x,t) = \kappa \frac{\partial^2 u}{\partial x^2}(x,t) + B(x)v(t), && 0 < x < L, \quad t > 0 \\
&u(x,0) = u_0(x), && 0 < x < L \\
&u(0,t) = 0, && t > 0 \\
&u(L,t) = 0, && t > 0 \\
&\frac{\partial u}{\partial t}(x,0) = 0, && 0 < x < L
\end{aligned}
$$

## Simulation Results

Figures generated in MATLAB:

<img width="980" height="242" alt="Simulation Result 1" src="https://github.com/user-attachments/assets/e1586d68-e5fc-481e-941f-5b9a1d883b8e" />
<img width="944" height="243" alt="Simulation Result 2" src="https://github.com/user-attachments/assets/c58cf90a-1c55-407f-9604-b362c744206e" />
<img width="1051" height="407" alt="Simulation Result 3" src="https://github.com/user-attachments/assets/0773c8d6-4320-4415-aea7-feb004cc53ce" />
<img width="1051" height="407" alt="Simulation Result 4" src="https://github.com/user-attachments/assets/b2caa600-db4c-4e8b-8ef8-ef37e00ea6d6" />
