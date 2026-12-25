# Field-Theoretic-LQR-Simulator-
As a personal project motivated by taking Cooper Union's BVP course (MA401, Prof. Robert Smyth), the theory of field theoretic optimal control was applied as a means of driving a field (e.g. heat profile) towards a desired configuration via an admissible control input. 

As an example, the one dimensional heat profile of an object was considered and modelled by the heat diffusion equation, which is a linear PDE. In order to drive the respective heat profile towards a target profile, an external heat flux is applied with respect to a pre-determined spatial distribution. By optimally choosing the external heat flux at each instant, assuming the system is controllable, the desired state will be achieved. 

Specific example:
-u(x,t) -- heat profile
-v(t) -- external heat flux
-B(x) -- spatial distribution 
-κ = 0.1 -- heat diffusivity
-L = 1.0 -- total length
-u0(x) = 0.8*sin(pi*x/L) + 0.4*sin(6*pi*x/L) - 0.2*sin(5*pi*x/L) -- initial heat profile

-u_target(x) = 0.5*sin(2*pi*x/L)^2 + (L-x)x -- target heat profile
-Q = 1 -- state penalization gain
-R = 1 -- control penalization gain

The BVP:
-∂u/∂t = κ∂²u/∂x² + B(x)v(t), 0<x<L, t>0
-u(x,0) = u0(x), 0<x<L
-u(0,t) = 0, t>0
-u(L,t) = 0, t>0
-∂u/∂t @ t=0 = 0, 0<x<L 

Figures generated in MATLAB:
<img width="980" height="242" alt="image" src="https://github.com/user-attachments/assets/e1586d68-e5fc-481e-941f-5b9a1d883b8e" />
<img width="1051" height="407" alt="image" src="https://github.com/user-attachments/assets/0773c8d6-4320-4415-aea7-feb004cc53ce" />
<img width="1051" height="407" alt="image" src="https://github.com/user-attachments/assets/b2caa600-db4c-4e8b-8ef8-ef37e00ea6d6" />





