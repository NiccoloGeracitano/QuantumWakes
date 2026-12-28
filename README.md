# QuantumWakes

Codes for the two-dimensional flow of a superfluid past an obstacle, described by the
Gross-Pitaevskii equation:

- `cpl/`: time-dependent simulations, written in [CPL](https://CPLcode.net);
- `freefem/`: steady states, continuation in the flow velocity and Bogoliubov-de Gennes
  stability, written in [FreeFem++](https://freefem.org).

They accompany the article

> N. Geracitano, F. Viola, P. Luchini, V. Citro, *A computational framework for steady-state
> continuation and Bogoliubov-de Gennes stability analysis of open quantum flows*, submitted
> to Computer Physics Communications.

## Equation

In the frame of the obstacle, with lengths in healing lengths $\xi$ and the potential in units of
the chemical potential $\mu$,

```math
i\,\partial_t\psi = -k^2\psi - \Delta\psi + V(x,y)\,\psi + \left(|\psi|^2-1\right)\psi ,
\qquad \psi \to e^{ikx}\ \text{far from the obstacle}.
```

The Mach number of the incoming flow is $\mathrm{Ma} = \sqrt{2} k$. Both codes solve for the scattered field
$\Psi = \psi - e^{ikx}$, which vanishes far from the obstacle for every $k$.

## Examples

The examples use a disk, an ellipse and a square, with $V_0 = 1.25$ and the default domain
$[-40, 120] \times [-50, 50]$.

**Fold of the steady branch** (`freefem/continuation.edp`). Steady wakes are followed in $k$ up
to the critical wavenumber $k_c$, where the branch folds back. The vertical axis is the $L^2$ norm
of the scattered field $\Psi_b$ of the steady state.

![Steady branches and folds for the three obstacles](docs/figures/folds.png)

**Time evolution** (`cpl/quantumwakes.cpl`). Above $k_c$ the obstacle sheds vortex
pairs. The animation shows the density $\lvert\psi\rvert^2$, with the flow from left to right, starting
at time 500 of the runs in `cpl/cases/`. The colour scale stops at $\lvert\psi\rvert^2 = 0.95$, which hides
the weak sound waves emitted together with the vortices.

![Vortex shedding past a disk, an ellipse and a square](docs/figures/shedding.gif)

## Running the codes

Time-dependent simulation (needs CPL and a C compiler with OpenMP):

```bash
cd cpl
CFLAGS=-fopenmp LDFLAGS=-fopenmp makecpl quantumwakes.cpl
OMP_NUM_THREADS=8 ./quantumwakes cases/disk.in
```

Steady branch and stability (needs FreeFem++ 4 with UMFPACK and ARPACK):

```bash
cd freefem
FreeFem++ -nw continuation.edp -shape disk
FreeFem++ -nw stability.edp    -shape disk
```

Replace `disk` with `ellipse` or `square` for the other obstacles. Parameters and output files
are described in [cpl/README.md](cpl/README.md) and [freefem/README.md](freefem/README.md).

## Using another obstacle

The obstacle enters only through the potential $V(x, y)$. Write it in the `custom` line of the
two codes:

```fortran
! cpl/quantumwakes.cpl, function Vobs
ELSE IF shape = "custom" THEN
  RESULT = V0*EXP(-((x/ax)^4 + (y/ay)^4))
```

```cpp
// freefem/shapes.idp
func Vcustom = V0*exp(-((x/ax)^4 + (y/ay)^4));
```

and run with `shape=custom` (CPL) or `-shape custom` (FreeFem++). For a much larger obstacle,
enlarge the domain as well.

## Citation and license

If you use these codes, please cite the article above (see [CITATION.cff](CITATION.cff)).
The code is released under the [MIT license](LICENSE).

## Contact

For questions about the codes, write to Niccolò Geracitano (niccolo.geracitano@gssi.it) or open
an issue on this page.
