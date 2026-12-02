# iEPSA: reproducing the computational study

Instructions for the computational study in **A Sharp Linear Iteration Bound for Objective-Preserving Basis Construction via Non-Monotonic Interior–Exterior Simplex Pivoting**, by Charalampos P. Triantafyllidis.

The entry point is `run_peerj_iepsa`. It runs the original and safeguarded solvers, including their subsequent optimization phase, and records the Phase I endpoints used in the paper.

## 1. Files and requirements

Place the four functions in one project folder, using these exact filenames. Remove any download suffixes or timestamps from the filenames.

| Filename | Role |
| --- | --- |
| `run_peerj_iepsa.m` | Runs the benchmark comparison and writes results. |
| `iepsa_19_d_bkp_lusol.m` | Original iEPSA implementation. |
| `iepsa_2027.m` | Safeguarded implementation. |
| `presolve_2026.m` | Presolver, called automatically by both solvers. |

The GitHub repository includes ZIP archives for the benchmark data and LUSOL. Extract both before running the comparison. The required setup is:

- **MATLAB with Optimization Toolbox**, providing `linprog` and `optimoptions`. The installed release must support the configured `linprog` options and the runner's `exportgraphics` PDF append option. The supplied files do not specify a tested MATLAB release.
- **The supplied LUSOL interface**, providing `lusol_obj`, including its `solveA`, `solveAt` and `repcol` methods and any required compiled components. Extract the LUSOL ZIP and add its MATLAB interface and required supporting folders to the MATLAB path. Any compiled components must be compatible with the installed MATLAB platform.
- **The supplied benchmark data**, extracted so that the MAT-files are directly inside `peerj_bench/` in the project folder. If the ZIP already contains a `peerj_bench` folder, place that folder beside `run_peerj_iepsa.m`. The study used 93 instances after removing one duplicate. The runner does not remove duplicate problems or search subfolders.
- **`iepsa_parameters.json`**, beside the four functions. The complete reference configuration is given below.

The solvers already contain their own row-reduction, slack, scaling and recovery helpers; no separate `lprref.m` is required.

Each benchmark MAT-file must contain the following fields. Variables are treated as nonnegative; separate bound arrays are not read by the runner.

| Field | Contents |
| --- | --- |
| `A` | Constraint coefficient matrix. |
| `b` | One right-hand-side value per row of `A`. |
| `c` | One objective coefficient per column of `A`. |
| `Eqin` | One constraint sense per row: `-1` for less than or equal, `0` for equality, `1` for greater than or equal. |
| `MinMaxLP` | Optional: `-1` for minimization or `1` for maximization. Omission means minimization. |

## 2. Shared experiment settings

Save the following as `iepsa_parameters.json`. These values match the archived `iepsa_parameters(3).json` associated with the benchmark results.

```json
{
  "reinv": 40,
  "MinMaxLP": -1,
  "presolve_flag": 1,
  "scale1": 0,
  "scale2": 0,
  "scaling_global_max": 1,
  "tol_gen": 1e-8,
  "tole1": 1e-8,
  "tole5": 1e-12,
  "tole72": 1e-8,
  "tole82": 1e-8,
  "tole71": 1e-5,
  "tole81": 1e-5,
  "lprref_tol": 1e-3,
  "step_int": 0.5,
  "max_iter": 10000000000000,
  "interval_up": 1000000,
  "tolerances": [1e-2, 1e-3, 1e-4, 1e-5, 1e-6, 1e-7, 1e-8, 1e-9, 1e-10, 1e-11, 1e-12, 1e-13],
  "tolerances2": [1e-2, 1e-3, 1e-4, 1e-5, 1e-6, 1e-7, 1e-8, 1e-9, 1e-10, 1e-11, 1e-12, 1e-13],
  "linprog": {
    "Algorithm": "interior-point",
    "Display": "none",
    "Presolve": "off",
    "MaxIterations": 100000,
    "MaxTime": 1000
  },
  "recovery": {
    "thresholds": [1e-2, 1e-3, 1e-4, 1e-5, 1e-6, 1e-7, 1e-8, 1e-9, 1e-10, 1e-11, 1e-12, 1e-13],
    "strong_frac": 0,
    "refactor_on_fail": true,
    "refinement_steps": 3,
    "primal_tolerance": 1e-8,
    "solve_tolerance": 1e-8
  },
  "guide_repair_attempts": 5,
  "guide_feasibility_tol": 1e-6,
  "basis_residual_tol": 1e-6,
  "objective_tol": 1e-8,
  "entry_parameter_tol": 1e-8,
  "objective_safeguard": true
}
```

The runner reads this file beside itself; each solver reads the copy beside its own function file. If the functions are stored separately, all copies must contain identical text. Both solvers obtain `MinMaxLP` and `step_int` from this file, overriding the corresponding function arguments. The runner converts maximization instances internally, so the shared `MinMaxLP` remains `-1`.

The paper used the custom presolver (`presolve_flag = 1`), disabled both scaling options, and enabled the objective safeguard. MATLAB's separate `linprog` presolve option is set to `off`.

## 3. Run the benchmark comparison

Replace the paths below with the project directory and the MATLAB interface directory extracted from the LUSOL ZIP. Add any further paths required by that LUSOL installation.

```matlab
cd('C:\path\to\iepsa');
addpath(pwd);
addpath('C:\path\to\lusol_interface');
which iepsa_19_d_bkp_lusol -all
which iepsa_2027 -all
which lusol_obj -all
T = run_peerj_iepsa();
```

The `which` commands should resolve the intended solver copies and the installed LUSOL interface. The runner processes every MAT-file directly in `peerj_bench` in filename order and calls both solvers on each problem. Run only the helper for the full comparison; it invokes the solvers and presolver automatically. Each solver initializes its own basis and feasible guide.

Solver execution uses a temporary working directory for intermediate MAT-files. Results are written to `peerj_results/`, beside `peerj_bench/`. Existing result files with the same names are overwritten.

For a P-code distribution, the corresponding `.p` files use the same function names and the same launch command. Keep the JSON file and extract the supplied benchmark and LUSOL ZIPs as described above. MATLAB gives a matching `.p` file precedence over `.m`, so regenerate or remove stale P-code before testing edited source files; see the [MATLAB P-code documentation](https://www.mathworks.com/help/matlab/ref/pcode.html).

## 4. Generated files

| File in `peerj_results/` | Contents |
| --- | --- |
| `phase1_comparison.csv` | Per-instance pivot counts, bounds, objectives, validation statuses and failure details. Updated after each instance. |
| `phase1_comparison.tex` | Two LaTeX longtables: pivot counts and objective diagnostics. Requires the `longtable` package. |
| `phase1_handoffs.pdf` | Multipage comparisons of first-feasibility and primal-handoff counts. |
| `phase1_handoffs_all.pdf` | All-instance primal-handoff plot in vector format. |
| `phase1_handoffs_all.png` | The same plot at 600 dpi. |
| `iepsa_parameters.json` | Copy of the settings used for the run. |

The returned MATLAB table `T` contains all benchmark rows, including unsuccessful runs. Complete solver logs and a MATLAB results MAT-file are not automatically saved.

## 5. Check the paper's analysis sample

The paper includes an instance in the paired analysis only when **both solvers report a primal handoff and a finite final objective**. A status of `ok` alone is insufficient: handoff can succeed before a later optimization error.

Here, `T` is the full results table and `P` is the paired subset. After the run, execute:

```matlab
paired = all(isfinite([T.OldHandoff T.NewHandoff ...
    T.OldOptimalObjective T.NewOptimalObjective]),2);
P = T(paired,:);
fprintf('Paired instances: %d\n',height(P));
fprintf('First feasibility, original / safeguarded: %.0f / %.0f\n', ...
    sum(P.OldFirst),sum(P.NewFirst));
fprintf('Primal handoff, original / safeguarded: %.0f / %.0f\n', ...
    sum(P.OldHandoff),sum(P.NewHandoff));
fprintf('Safeguarded handoff fewer / tied / more: %d / %d / %d\n', ...
    nnz(P.NewHandoff<P.OldHandoff),nnz(P.NewHandoff==P.OldHandoff), ...
    nnz(P.NewHandoff>P.OldHandoff));
```

To inspect an existing run without rerunning the solvers, first load its CSV:

```matlab
T = readtable(fullfile('peerj_results','phase1_comparison.csv'));
```

Expected manuscript results for the **81 paired instances**:

| Quantity | First feasibility | Primal handoff |
| --- | ---: | ---: |
| Original total pivots | 22,427 | 29,769 |
| Safeguarded total pivots | 17,018 | 22,142 |
| Reduction in total pivots | 24.1% | 25.6% |
| Safeguarded fewer / tied / more | 38 / 30 / 13 | 55 / 12 / 14 |

Use `PivotBound` for bound comparisons in the paired sample. When the safeguarded solver reports its Phase I summary, this field records the transformed model's allowance. Rows without that summary can retain the runner's input-size estimate. Subtracting the input constraint count from the input variable count can give a different value. At primal handoff, the paper reports 13 original runs above the recorded bound and no safeguarded runs above it.

`NewGapGuarantee` records the objective-safeguard check. The paper reports 76 validated comparisons and five with initial-guide feasibility unvalidated. Handoff improved the initial objective in 75 instances and matched it in six; five of the improvements belong to the unvalidated group. A lower objective alone does not establish a validated safeguard.

For the paper's sensitivity analysis, `finalScale` is the row-wise objective scale, `agree` marks final-objective agreement, and `S` is the retained subset:

```matlab
finalScale = max([ones(height(P),1),abs(P.OldOptimalObjective), ...
    abs(P.NewOptimalObjective)],[],2);
agree = abs(P.OldOptimalObjective-P.NewOptimalObjective) <= 1e-6*finalScale;
S = P(agree,:);
fprintf('Agreement subset: %d; handoff original / safeguarded: %.0f / %.0f\n', ...
    height(S),sum(S.OldHandoff),sum(S.NewHandoff));
```

The expected subset contains 78 instances, excluding `bnl1`, `p0548` and `sctap3`, with handoff totals of 28,278 and 20,961 respectively, a reduction of 25.9%.

## 6. Interpretation and reproduction scope

- **First feasibility** counts pivots to the first primal- or dual-feasible basis. **Primal handoff** counts pivots to the primal-feasible basis passed to the subsequent EPSA optimization phase. An endpoint reached at initialization counts as zero. These counts exclude guide construction and optimization after handoff; use the runner's columns rather than a solver's total iteration output.
- With the reference presolve settings, reported objectives refer to the internally transformed models. Presolve objective offsets are not restored. `NewHandoffWorsening` is measured in the internal minimization convention; negative values denote improvement.
- The generated LaTeX tables and plots cover all scanned instances. The paper's aggregate Table 1 and final figure layouts are not generated automatically by these four files. The CSV supplies the numerical results for the paper's filtered analysis; reproducing the final figures also requires their plotting sources.
- Preserve the benchmark collection, solver versions, full settings and MATLAB/LUSOL environment. Changes to initialization, tolerances or numerical libraries can alter pivot sequences. Check the expected counts before treating a run as a reproduction of the reported experiment.
