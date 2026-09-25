### Input generation

https://github.com/ORNL-Fusion/ips-fastran-doc/blob/main/references/xfastran.md

```
xfastran_d3d.py \
--snap \
--profile='quickfit' \
--shot=204988 \
--efitdir='/fusion/projects/xpsi/energetic_particles/degrandchampg/high_qmin/2024/fastran/draft0/kin_efits' \
--profdir='/fusion/projects/xpsi/energetic_particles/degrandchampg/high_qmin/2024/fastran/draft0/quickfits' \
--time=1305 \
--dtavg=50 \
--rdir='SIMULATION' \
--nb \
--dtbeam_avg=50 \
--ec \
--dtech_avg=50 \
--input
```

### Snapshot analysis

fastran_scenario.config

```
[PORTS]
    NAMES = INIT DRIVER EQ0 TR0 EC NB EQ TR
    PREPROCESS = EQ0 TR0 EC NB
```

### One time step evolution with TGLF 

fastran_scenario.config

```
[PORTS]
    NAMES = INIT DRIVER EQ0 TR0 EC NB EQ TR
    PREPROCESS = EQ0 TR0 EC NB
```

infastran

```
&INFASTRAN
  DT = 0.02
  MAXITER_RELAX = 100
  ERROR = 1e-7
  NRHO = 100
  NRHO_TRANSPORT = 50
  RHO_BDRY = 0.82
  ALPHA_CHI = 0.1
  ERROR_E = 1.0e-10
  ERROR_I = 1.0e-10
  ERROR_V = 1.0e-10
  ERROR_N = 1.0e-10
  ISOLVER = 1
  IRELAX = 'picard_cf'
  SOLVE_NE = 1
  SOLVE_TE = 1
  SOLVE_TI = 1
  SOLVE_V = 0
  SOLVE_J = 0
  MODEL_CHI = 'tglf'
  MODEL_BOOTSTRAP = 'sauter'
  MODEL_NEOCLASS = 'nclass'
  MULTI_NEO_E = 1.0
  MULTI_NEO_I = 1.0
  MULTI_NEO_V = 1.0
  MULTI_NEO_N = 1.0
  MULTI_CHI_E = 1.0
  MULTI_CHI_I = 1.0
  MULTI_CHI_V = 1.0
  MULTI_CHI_N = 1.0
  CONST_CHI_E = 0.1
  CONST_CHI_I = 0.1
  CONST_CHI_V = 0.1
  CONST_CHI_N = 0.01
  MAX_CHI_NEO_I = 10.0
  LIMIT_CHI_E = 0
  LIMIT_CHI_I = 0
  LIMIT_CHI_N = 0
  LIMIT_CHI_V = 0
  RELAX_J = 0
  DT_RELAX_J = 10.0
  DT_STEP_RELAX_J = 0.01
  INCLUDE_FUSION = 0
  INCLUDE_NHE = 0
  TAUP = 0.425
  MODEL_DENSITY = 0
/
```

### TGLF Evolution

```
[ITERATION_LOOP]
    MODE = REGULAR
    NSTEP = 10
    NSTEP_PREPROCESS = 1
```

### TGLF SAT0/SAT1/SAT2

intglf for SAT0

```fortran
&intglf
    tglf_ns_in = 3

    tglf_mass_in(1) = 2.723D-4
    tglf_mass_in(2) = 1.0
    tglf_mass_in(3) = 6.0

    tglf_zs_in(1) = -1.0
    tglf_zs_in(2) = 1.0
    tglf_zs_in(3) = 6.0

    tglf_xnu_model_in = 2

    tglf_alpha_quench_in = 1.0
    tglf_alpha_e_in = 1.0

    tglf_use_bper_in = .true.
    tglf_use_bpar_in = .false.
/
```

intglf for SAT2

```fortran
&intglf
    tglf_ns_in = 3

    tglf_mass_in(1) = 2.723D-4
    tglf_mass_in(2) = 1.0
    tglf_mass_in(3) = 6.0

    tglf_zs_in(1) = -1.0
    tglf_zs_in(2) = 1.0
    tglf_zs_in(3) = 6.0

    tglf_xnu_model_in = 3

    tglf_alpha_quench_in = 0.0

    tglf_alpha_e_in = 1.0
    tglf_alpha_p_in = 1.0
    tglf_alpha_zf_in  = 1.0
    tglf_alpha_mach_in = 0.0

    tglf_use_bper_in = .true.
    tglf_use_bpar_in = .false.

    tglf_sat_rule_in = 2

    tglf_nbasis_min_in = 2
    tglf_nbasis_max_in = 6
/
```

intglf for SAT2

```fortran
&intglf
    tglf_ns_in = 3

    tglf_mass_in(1) = 2.723D-4
    tglf_mass_in(2) = 1.0
    tglf_mass_in(3) = 6.0

    tglf_zs_in(1) = -1.0
    tglf_zs_in(2) = 1.0
    tglf_zs_in(3) = 6.0

    tglf_xnu_model_in = 3

    tglf_alpha_quench_in = 0.0

    tglf_alpha_e_in = 1.0
    tglf_alpha_p_in = 1.0
    tglf_alpha_zf_in  = 1.0
    tglf_alpha_mach_in = 0.0

    tglf_use_bper_in = .true.
    tglf_use_bpar_in = .false.

    tglf_sat_rule_in = 1

    tglf_nbasis_min_in = 2
    tglf_nbasis_max_in = 6
/
```


### Utils

collect time outputs

```
collect_timetrace.py --rundir=. --into=OUTPUT --force --dt=20
```

### Perlmutter environment

```
module load python
conda activate /global/common/software/atom/perlmutter/cesol/conda/prerelease
```