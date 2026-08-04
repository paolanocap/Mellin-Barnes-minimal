# MB Tools — Minimal Cluster Build #

A stripped-down distribution of the [MB Tools](https://github.com/paolanocap/Mellin-Barnes) Mellin-Barnes
integral package, containing only what's needed to build and run `MB.m`'s numerical integration on a
cluster: no example notebooks, documentation, or the companion `MBcreate.m`/`MBresolve.m`/`barnesroutines.m`
tools. For the full toolset and documentation see the
[main repository](https://github.com/paolanocap/Mellin-Barnes).

### Contents ###

* `MB.m` — the MB package itself (v1.4, by Michal Czakon; see `hep-ph/0511200`)
* `extra/Cuba-4.2.2/` — the [Cuba](http://www.feynarts.de/cuba/) integration library by Thomas Hahn
  (Cuhre and Vegas routines are used by `MBintegrate`), licensed under LGPLv3 (`extra/Cuba-4.2.2/COPYING`)
* `extra/libgamma/` — small Fortran library by Michael Czakon (derived from CERNLIB Mathlib) for
  evaluating the Gamma and PolyGamma functions
* `usr/` — empty skeleton (`lib`, `lib64`, `bin`, `include`, `share`) that the build populates
* `test.m` — a minimal smoke test for the built pipeline
* `Makefile` — builds Cuba and libgamma and installs them into `usr/`

### Requirements ###

* Wolfram Mathematica v9+ (with a `wolfram`/`math` kernel license) to run `MB.m` itself
* `gfortran` to compile the Fortran integrands `MBintegrate` generates, and to build libgamma
* A C compiler (`gcc`/`cc`) and standard autotools (`configure`/`make`) to build Cuba

### Build ###

```
make
```

This runs Cuba's `configure`/`make lib`/`make install` into `usr/`, builds `libgamma.a` and copies it to
`usr/lib/`, then runs `test.m` as a smoke test. If Mathematica isn't available non-interactively on your
cluster nodes, run everything except the last step manually:

```
cd extra/Cuba/ && ./configure --prefix=$(pwd)/../../usr/
export ARFLAGS=rv
make -C ../../extra/Cuba lib
make -C ../../extra/Cuba install
make -C ../../extra/libgamma
cp -f extra/libgamma/libgamma.a usr/lib/
```

Once built, `MBintegrate` compiles each generated Fortran integrand with:

```
gfortran -O -o <exec> <source>.f -Lusr/lib -lgamma -lcuba
```

so `Get["MB.m"]` from a working directory containing `usr/lib/{libgamma.a,libcuba.a}` is all that's needed
to evaluate integrals.

### Fallback without Cuba/gfortran ###

For quick tests independent of Cuba and gfortran, pass `MaxNIntegrateDim -> your_dim` to `MBintegrate` —
this uses Mathematica's own `NIntegrate` instead of the compiled Fortran path.
