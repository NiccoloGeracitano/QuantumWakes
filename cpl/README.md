# CPL time stepper

`quantumwakes.cpl` integrates the Gross-Pitaevskii equation for a superfluid flowing
past an obstacle, written for the scattered field $\Psi = \psi - e^{ikx}$ (Eq. 3.1 of the paper):

```math
\partial_t\Psi = -i\,(1-\sigma)\Big[-(\Delta+k^2)\Psi + \big(V+|\psi|^2-1\big)\psi\Big] - \sigma\,\Psi ,
\qquad \psi = \Psi + e^{ikx}.
```

| ingredient | implementation |
|---|---|
| space | uniform grid of spacing `h`; $\Delta + k^2$ by second-order centred differences, with the central coefficient $-(2\cos kh + 2)/h^2$ so that $e^{ikx}$ is an exact discrete solution |
| time | classical fourth-order Runge-Kutta |
| inlet, top, bottom | absorbing layer of thickness `Ls`, $\sigma$ growing linearly from 0 to `sigmax`; $\Psi = 0$ on the outer boundary |
| outlet | convective condition $\partial_t\Psi + 2k(\partial_x - ik)\Psi = 0$ (Eq. 3.2), two-point upwind discretisation (Eq. 3.5) |
| parallelism | OpenMP |

## Build and run

You need [CPL](https://CPLcode.net) and a C compiler with OpenMP.

```bash
CFLAGS=-fopenmp LDFLAGS=-fopenmp makecpl quantumwakes.cpl    # creates ./quantumwakes
OMP_NUM_THREADS=8 ./quantumwakes cases/disk.in
```

Without the flags the program builds and runs single-threaded. On the default demo grid
($416 \times 281$ points), $10^4$ RK4 steps take a few seconds on a workstation.

## Parameters

Every parameter has a default; a case file overrides any subset with `name=value`
lines, in any order. Comments (lines starting with `!`) go after the parameters, as in
`cases/*.in`.

| name | default | meaning |
|---|---|---|
| `shape` | `disk` | `disk`, `ellipse`, `square` or `custom` (see `Vobs` in the source) |
| `V0` | 1.25 | potential intensity $V_0/\mu$ |
| `d` | 4 | disk radius $\alpha = d/\xi$, or square half-size |
| `ax`, `ay` | 2, 6 | ellipse semi-axes along / across the flow |
| `k` | 0.30 | inflow wavenumber; Mach number $\mathrm{Ma} = \sqrt{2} k$ |
| `h`, `dt` | 0.4, 0.02 | grid spacing and time step (RK4 needs $dt \lesssim 0.35 h^2$) |
| `Lin`, `Lout`, `Ly` | 40, 120, 50 | physical domain [-`Lin`, `Lout`] $\times$ [-`Ly`, `Ly`] |
| `Ls`, `sigmax` | 6, 1 | absorbing-layer thickness (added outside the domain) and maximum $\sigma$ |
| `Tend`, `Tsave` | 500, 2 | final time and snapshot interval |
| `tolstop` | 0 | stop when $\max\lvert\partial_t\Psi\rvert$ < `tolstop` (0: run to `Tend`) |
| `init` | `none` | start from the `Psi_final.bin` of a previous run on the same grid instead of $\Psi = 0$; since $\Psi \to 0$ far away, this works for any $k$ |
| `outdir` | `results` | output folder |

## Output (in `outdir`)

| file | content |
|---|---|
| `meta.txt` | all parameters and the index range `nxl..nxh`, `nyl..nyh` (`x = ix*h`, `y = iy*h`) |
| `dens_<n>.bin` | $\lvert\psi\rvert^2$ at time `n*Tsave`, float32, x index fastest: `np.fromfile(f, np.float32).reshape(ny, nx)` |
| `psi_final.bin`, `Psi_final.bin` | final total field $\psi$ and scattered field $\Psi$ (for `init=`), (Re, Im) float64 pairs, same ordering |
| `probes.txt` | $t$, $\lvert\psi\rvert^2$ on the two flanks of the obstacle, at $x = 0$, $y = \pm(d + 2)$ ($y = \pm(a_y + 2)$ for the ellipse), and in the wake at $(20, 5)$ |
| `monitor.txt` | $t$, $\max\lvert\partial_t\Psi\rvert$ over the last output interval (tends to 0 for a steady flow) |
