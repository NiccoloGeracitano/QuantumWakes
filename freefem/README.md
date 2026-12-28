# FreeFem++ continuation and stability toolbox

P1 finite elements on a structured mesh of right-angled triangles (cathetus `h`), with the
stationary problem written for the scattered field $\Psi = A + iB = \psi - e^{ikx}$ (Eq. 3.6).
The boundary conditions do not depend on $k$, so $k$ can join the unknowns of a
pseudo-arclength continuation.

| file | role |
|---|---|
| `params.idp` | all parameters and their defaults; each can be overridden from the command line (`-name value`) |
| `shapes.idp` | the obstacle potential $V(x, y)$: the only file to change for a new shape |
| `common.idp` | mesh, absorbing layer $\sigma$, residual $G$ (3.6), Jacobian $G_{[A,B]}$ and parameter derivative $G_k$ (3.11), Newton iterations (3.7) |
| `continuation.edp` | Newton at $k_0$, then pseudo-arclength continuation (Algorithm 1) through the fold $k = k_c$ |
| `stability.edp` | Bogoliubov-de Gennes problem (3.13)-(3.14): leading direct modes with ARPACK, adjoint modes from the Hermitian-transposed pencil (3.15) |

## Run

```bash
FreeFem++ -nw continuation.edp -shape disk                 # branch up to and beyond the fold
FreeFem++ -nw stability.edp    -shape disk                 # modes of the state at the fold
FreeFem++ -nw stability.edp    -shape disk -bf BF_<j>.txt -k 0.265  # any saved state, re-converged at a given k
```

`-preset demo` (default) uses the box $[-40, 120] \times [-50, 50]$, about $2 \times 10^5$ unknowns.
`-preset paper` uses the domain of the paper, $D = [-60, 320] \times [-80, 80]$, with about $8 \times 10^5$ unknowns.

## Main options

| option | default | meaning |
|---|---|---|
| `-shape` | `disk` | `disk`, `ellipse`, `square`, `custom` |
| `-V0`, `-d`, `-ax`, `-ay` | 1.25, 4, 2, 6 | potential intensity, disk radius $\alpha$ / square half-size, ellipse semi-axes |
| `-preset`, `-h` | `demo`, 0.4 | domain and mesh size; `-xl -xr -yl` set the box [-`xl`, `xr`] $\times$ [-`yl`, `yl`] directly |
| `-Lsx -Lso -Lsy -asp` | 8, 12, 8, 0.15 | width of the absorbing layer at inlet, outlet, top/bottom, and its tanh steepness |
| `-k0` | 0.10 | wavenumber of the first Newton solve ($\mathrm{Ma} = \sqrt{2} k$) |
| `-ds -dsmax` | 1, 5 | initial and maximum arclength step (adapted to the Newton iteration count) |
| `-tol` | 1e-8 | Newton tolerance on the $L^2$ norm of the increment |
| `-nsteps -kstop -nsave` | 300, 0.02, 5 | maximum number of steps; stop once $k$ is below $k_c$ by more than `kstop`; save every nsave steps |
| `-bf -k` | `BF_fold.txt` | base state analysed by `stability.edp`; optional re-convergence at wavenumber $k$ |
| `-shift -nev -ncv` | 1e-4, 40, 100 | ARPACK shift, number of eigenvalues, Krylov dimension |
| `-out` | `results/<shape>_<preset>` | output folder |

`stability.edp` computes the `-nev` eigenvalues closest to `-shift` and reports the one with the
largest real part among them. On domains larger than that of the paper, or far past the fold,
increase `-nev` and `-ncv`, or move `-shift`, to make sure that the most unstable mode is included.

## Output

* `branch.txt`: step, $k$, Ma, $\mathrm{Re}\ \Psi(0, y_p)$, $\lVert\Psi\rVert_{L^2}$, arclength step.
* `BF_<j>.txt`, `BF_fold.txt`: $k$ on the first line, then the $[A, B]$ coefficients. Each has
  a matching `_rho.txt` (nodal values of $\lvert\psi\rvert^2$, vertex order of `mesh.msh`) and a `.vtu` for ParaView.
* `fold.txt`: $k_c$ and the corresponding Mach number (written only if the branch has turned back within `-nsteps` steps).
* `modes_k<k>/`: `spectrum.txt` (direct and adjoint eigenvalues, Krein integrals of $\lvert P\rvert^2 - \lvert Q\rvert^2$);
  `direct.vtu` and `adjoint.vtu` ($\lvert P\rvert^2$, $\lvert Q\rvert^2$, $\mathrm{Re}\ P$, $\mathrm{Im}\ P$), plus `_absP2.txt` / `_absQ2.txt` nodal values.
