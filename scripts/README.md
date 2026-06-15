# Plotting scripts and batch executor

Python plotting scripts and a Bash executor for batch BO runs offline.

In the filenames below, `*` can be either `phase` or `antiphase`, indicating the target dynamics searched during the bayesian optimization (BO).

## [`bo_history_plot.py`](bo_history_plot.py)

Analyzes a Bayesian Optimization **(BO) history** in JSONL format and generates plots and **statistics**. All outputs are optional; only the requested ones are generated.

### Execution

The **execution** can be done with the **Makefile** knowing that the plot files generated/targets are:
- `figures/bo_history_offline_syn_i_*_acc_max.png`
- `figures/bo_history_offline_syn_i_*_avg_scores.png`
- `figures/bo_history_offline_syn_i_*_scores.png`
- `figures/bo_history_offline_syn_i_*_ard_lss.png`
- `data/bo_history_offline_syn_i_*_avg_execution_time.txt`
- `data/bo_history_offline_syn_i_*_avg_best_params.csv`
- `figures/bo_history_rtxi_syn_model_ifast_islow_*_acc_max.png`
- `figures/bo_history_rtxi_syn_model_ifast_islow_*_scores.png`
- `figures/bo_history_rtxi_syn_model_ifast_islow_*_ard_lss.png`

To execute it manually:

```bash
python bo_history_plot.py <input_jsonl> [optionals]
```

| Argument | Description |
|---|---|
| `input_jsonl` | Path to the input JSONL file. |
| `--output_max_score <path>` | Path to the output PNG file for the accumulated maximum score per evaluation plot (convergence). Supports one or multiple executions. |
| `--output_avg_scores <path>` | Path to the output PNG file for the average score and its components per evaluation plot. Supports only multiple executions. |
| `--output_scores <path>` | Path to the output PNG file for the score and its components per evaluation plot of a single run. Supports only one execution. |
| `--output_ard_lss <path>` | Path to the output PNG file for the parameter importance plot (inverse of ARD lengthscales of each parameter). Supports one or multiple executions. |
| `--output_avg_execution_time <path>` | Path to the output TXT file to save the mean optimization time and its standard deviation. Supports one or multiple executions. |
| `--output_avg_best_params <path>` | Path to the output CSV file to save the mean and standard deviation of the best parameters found. Supports one or multiple executions. |
| `--row_index <int>` | Row/run index for the scores plot (default 0). |
| `--initial_samples <int>` | Number of initial samples to draw a dividing line in all scores plots. |
| `--xtick_step <int>` | Major x-axis tick step for all scores plots. |
| `--xminor_step <int>` | Minor x-axis tick step for the single-run scores plot. |

---

## [`hindmarsh-rose_modified_plot.py`](hindmarsh-rose_modified_plot.py)

Plots the voltage trace of the **modified Hindmarsh-Rose neuron** model from a CSV with its time series of variables.

### Execution

The **execution** can be done with the **Makefile** knowing that the plot file generated/target is [`figures/hindmarsh-rose_modified.png`](../figures/hindmarsh-rose_modified.png). To execute it manually:

```bash
python hindmarsh-rose_modified_plot.py
```

---

## [`offline_syn_plot.py`](offline_syn_plot.py)

Plots **membrane potentials and synaptic currents** from a CSV file obtained from a simulation with the **result parameters** of the **offline BO**.

### Execution

The **execution** can be done with the **Makefile** knowing that the plot files generated/targets are `figures/offline_syn_i_*.png`. To execute it manually:

```bash
python offline_syn_plot.py <input_csv> <output_png> <plot_mode> <pre_is_reg>
```

| Argument | Description |
|---|---|
| `input_csv` | Path to the input CSV file. |
| `output_png` | Path to the output PNG file. |
| `plot_mode` | Current to show: `-1` (none), `0` (i_fast), `1` (i_slow), or `2` (i, i_fast and i_slow). |
| `pre_is_reg` | Presynaptic neuron flag: `0` (model) or `1` (recording). |

---

## [`rtxi_syn_plot.py`](rtxi_syn_plot.py)

Plots **membrane potentials and synaptic currents** from a HDF5 file obtained from a recording **in RTXI** with the **result parameters** of the **online/RTXI BO**.

### Execution

The **execution** can be done with the **Makefile** knowing that the plot files generated/targets are `figures/rtxi_syn_model_ifast_islow_*.png`. To execute it manually:

```bash
python rtxi_syn_plot.py <input_h5> <output_png> <plot_mode_12> <plot_mode_21> <n1_is_live> <n2_is_live> <single_axis>
```

| Argument | Description |
|---|---|
| `input_h5` | Path to the input HDF5 file. |
| `output_png` | Path to the output PNG file. |
| `plot_mode_12` | Current to show in direction `1->2`: `-1` (none), `0` (i_fast), `1` (i_slow), or `2` (i, i_fast and i_slow). |
| `plot_mode_21` | Current to show in direction `2->1`: `-1` (none), `0` (i_fast), `1` (i_slow), or `2` (i, i_fast and i_slow). |
| `n1_is_live` | Neuron 1 flag: `0` (model) or `1` (live). |
| `n2_is_live` | Neuron 2 flag: `0` (model) or `1` (live). |
| `single_axis` | `1` for a single Y axis, `0` for separate axes. |

### Main Requirements

| Requirement | Description |
|---|---|
| [h5py](https://www.h5py.org/) | HDF5 files reading |

---

## Common Python plotting scripts requirements

| Requirement | Description |
|---|---|
| [numpy](https://numpy.org/) | Numerical computations |
| [matplotlib](https://matplotlib.org/) | Plot generation |
| [pandas](https://pandas.pydata.org/) | CSV files reading |

---

## [`offline_i_executor.sh`](offline_i_executor.sh)

Bash script that runs **20 iterations of the offline BO** (from the [tfg-code](https://github.com/marcogomezhernandez2004/tfg-code) repository) for both phase and antiphase configurations, with specific arguments, and generating the JSONL histories and YAML parameter files.

### Execution

The **execution** can be done manually with:

```bash
bash offline_i_executor.sh
```

### Main Requirements

| Requirement | Description |
|---|---|
| [Offline `bo` executable](https://github.com/marcogomezhernandez2004/tfg-code) | The main BO program from [tfg-code](https://github.com/marcogomezhernandez2004/tfg-code). It is assumed to be placed at `../codigos/offline/build/bo`, although this directory can be changed in the script variables. Obviously, the dependencies of this program need to be satisfied (explained in the repository). |
