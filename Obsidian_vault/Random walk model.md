### Definition
A model which approximates the behavior of molecules experiencing [[Diffusion]].


### Theory based argument
If we observe the movement of particles experiencing diffusion with a statistical view, upon the micorscopic movement, we see that the movement of molecules is dominated by the thermally induced random movement. As the movement is random we can approximate the movement of each molecule with an average value.
This leads us to the following averages:
$$
\begin{align}
\langle \tau \rangle &=\text{average collision time interval} \\
\langle l \rangle &=\text{average distance between collision} \\
\langle v \rangle &=\text{average velocity between collisions}
\end{align}
$$



### Method
We lock the time interval $\tau$ to some constant time value.
The random walk then follows:
1. Every time step $\tau$ each molecule experiences either one collision and therefore changes direction or stops, or no collision and therefore continues going.
2. Between each time step, each molecule travels one constant distance $l$ 

