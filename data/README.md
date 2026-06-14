# Simulation outputs, BO histories, and derived statistics

## Common formats

- **BO histories (`.jsonl`)**: One JSON object per line, where each one represents a different BO run. Contains the following top-level fields:
  - `score_history`: object containing the arrays `scores`, `range_scores`, and `shape_scores` (one value per evaluation).
  - `ARD_lss`: object containing each parameter name (`R`, `e_syn`, `g_fast`, `g_slow`, `k1`, `s_fast`, `s_slow`, `v_fast`, `v_slow`) mapped to its corresponding ARD kernel lengthscale value. In the online version, parameters are nested by synapse direction (`1->2` and `2->1`).
  - `best_params`: object containing the best found combination of parameters. Same format and nesting for the online version as `ARD_lss`.
  - `optimization_time`: total optimization time in seconds (number).
- **RTXI experiment data (`.h5`)**: HDF5 files containing experiment data **recorded in RTXI** with the `data_recorder` module. The structure is `Trial1/Synchronous Data/Channel Data`, a 2D array with one column per channel. In this case the channels are named:
  - `1 Bidirectional Chemical Synapse BO 13 Vpre 12 mV`
  - `2 Bidirectional Chemical Synapse BO 13 Vpost 12 mV`
  - `3 Bidirectional Chemical Synapse BO 13 Ifast 12 nA`
  - `4 Bidirectional Chemical Synapse BO 13 Islow 21 nA`
  The important part of these names is the combination of the **signal type** (`Vpre`, `Vpost`, `Current`, `Ifast`, `Islow`) and the **synapse direction** (`12` or `21`). The period is stored in `Trial1/Period (ns)`.
- **Offline implementation output parameters (`.yaml`)**: Key-value pairs with the numeric values of the synapse parameters, with the same format as in the BO histories.
- **Derived statistics (`.txt`)**: Plain-text files containing exactly two lines: `Mean: <value>` and `Standard deviation: <value>`.

## Files

First of all, it must be mentioned that the **offline** implementation used an **unidirectional** synapse, searching for **both components of the current** (fast and slow). The presynaptic neuron was a CSV **recording from a living neuron**, and the postsynaptic one was a modified Hindmarsh rose neuronal **model**.

On the other hand, the **online** implementation used a **bidirectional** chemical synapse and searched for the **fast component** in **one direction** and the **slow component** in the **other**. In this case, both neurons were modified Hindmarsh-Rose **models**.

In the filenames and descriptions below, `*` can be either `phase` or `antiphase`, indicating the target dynamics searched during the bayesian optimization (BO).

| File | Description | Generator |
|---|---|---|
| `hindmarsh-rose_modified.csv` | Time series of **variables** of the **modified Hindmarsh-Rose neuronal model**. Columns: `t, x, y, z` (time, variable x/membrane voltage, variable y, variable z). | `bin/hindmarsh-rose_modified_sim` |
| `offline_syn_i_*.csv` | Time series of the **membrane potentials and synaptic currents** simulated with the **result parameters** of the **offline BO**. Columns: `t, v_pre, v_post, i, i_fast, i_slow`. | `bin/offline_syn_sim` |
| `sample_syn_params_i_*_<run_number>.yaml` | Result parameters from a **representative offline BO run** of the 20 performed (run 5 for `phase`, run 19 for `antiphase`; 20 performed for each one). | Offline BO via `scripts/offline_i_executor.sh` |
| `rtxi_syn_model_ifast_islow_*.h5` | Time series of the **membrane potentials and synaptic currents** recorded **in RTXI** with the **result parameters** of the **online/RTXI BO**, and other data. | `data_recorder` RTXI module |
| `bo_history_offline_syn_i_*.jsonl` | **BO history** of the **20 executions** of the **offline** BO. | Offline BO via `scripts/offline_i_executor.sh` |
| `bo_history_rtxi_syn_model_ifast_islow_*.jsonl` | **BO history** of the **online/RTXI** BO, with only one execution. | Online/RTXI BO module |
| `bo_history_offline_syn_i_*_avg_execution_time.txt` | **Mean** and **standard deviation** of **execution times** across the 20 **offline** BO runs. | `scripts/bo_history_plot.py` |
| `bo_history_offline_syn_i_*_avg_best_params.csv` | **Mean** and **standard deviation** of **result parameters** across the 20 **offline** BO runs. Columns: `param, mean, std`. | `scripts/bo_history_plot.py` |
