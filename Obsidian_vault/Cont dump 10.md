
### Stress boundary condition (navier stokes / momentum field)
A stress boundary condition is one where the force per area at the boundary is known. From this the following is given: $\vec{F}_{known}=\bar{\bar{\sigma}}\cdot \vec{n}$

An example is a bucket of water at rest. Here we know the atmospheric presser $p_{0}$. This means we have some external force per area at the boundary of the water as: $\vec{F}_{0}=p_{0}(-\vec{n})$ where $\vec{n}$ is the normal vector for the water.
From this using the definition of the [[Stress tensor]] and assuming the water to be [[Incompressible]] we get: $p_{0}(-\vec{n})=-p \bar{\bar{1}}+\eta[\nabla \vec{v}+(\nabla \vec{v})^{T}]$