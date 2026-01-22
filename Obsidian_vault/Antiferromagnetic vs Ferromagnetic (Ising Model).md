The **Ising model** describes magnetic interactions between spins on a lattice. Each spin $s_i$ can be either $+1$ (up) or $-1$ (down).

#### Hamiltonian (Energy Function)

$$
H = -J \sum_{\langle i,j \rangle} s_i s_j - h \sum_i s_i
$$

- $s_i \in \{-1, +1\}$: spin at site $i$  
- $J$: interaction constant  
- $h$: external magnetic field  
- $\langle i,j \rangle$: sum over nearest neighbors

#### Magnetic Behavior

#### Ferromagnetic ($J > 0$)

- Spins prefer **alignment** (same direction)
- Ground states: all spins up or all spins down
- External field $h$ reinforces alignment
- Produces **net magnetization**

#### Antiferromagnetic ($J < 0$)

- Spins prefer **anti-alignment** (opposite direction)
- Ground state: alternating spin pattern (e.g., checkerboard in 2D)
- External field $h$ **competes** with anti-alignment
- Often results in **zero net magnetization**

### Key Differences

| Feature              | Ferromagnetic ($J > 0$) | Antiferromagnetic ($J < 0$) |
|----------------------|--------------------------|------------------------------|
| Preferred Spin State | Aligned                  | Anti-aligned                 |
| Response to Field    | Reinforced               | Competing                    |
| Net Magnetization    | Large                    | Zero or small                |

This model helps explain the macroscopic magnetic properties of materials based on microscopic spin interactions.
