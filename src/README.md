# C++ simulation programs

C++ simulation programs used to generate some data files. Both use the Neun library and a Runge-Kutta 4 integrator.

In the directory [`aux/`](aux/) there are auxiliar sources from the main program (see [tfg-code](https://github.com/marcogomezhernandez2004/tfg-code)) needed by the programs explained below (constants, the scaling function...).

## [`hindmarsh-rose_modified_sim.cpp`](hindmarsh-rose_modified_sim.cpp)

Simulates the modified Hindmarsh-Rose neuronal model and writes the time series into a CSV.

### Usage

The **compilation** and **execution** can be done with the **Makefile**. The executable generated/target is `bin/hindmarsh-rose_modified_sim` and the data file generated/target, [`data/hindmarsh-rose_modified.csv`](../data/hindmarsh-rose_modified.csv).

### Main Requirements

| Requirement | Description | Version |
|---|---|---|
| [Neun](https://github.com/GNB-UAM/Neun/tree/437c5b95898a0542f2c96a5344856d8dac12ad52) | Neuronal and synapse model library to build dynamical systems | commit `437c5b9` |

---

## [`offline_syn_sim.cpp`](offline_syn_sim.cpp)

Simulates the **unidirectional** synaptic interaction from a CSV **recording from a living neuron** to a modified Hindmarsh-Rose neuronal **model**, using both components of the current with the parameters specified on a YAML file, which is the result of an **offline** Bayesian Optimization (BO). It calculates and stores the time series of the **membrane potentials and synaptic currents** in a specfied CSV file.

### Usage

The **compilation** can be done with the **Makefile** knowing that the executable generated/target is `bin/offline_syn_sim`.

The **execution** can also be done with the **Makefile** knowing that the data files generated/targets are `data/offline_syn_i_*.csv` (where `*` can be `phase` or `antiphase`), but with specific arguments. To execute it manually:

```bash
./bin/offline_syn_sim <csv_path> <column_idx> <csv_step> <start_time> <stabilization_time> <use_time> <observation_time> <syn_component> <subsampling> <params_yaml_path> <output_csv_path>
```

| Argument | Description |
|---|---|
| `<csv_path>` | Path to the CSV file containing the presynaptic voltage recording. |
| `<column_idx>` | Column index of the voltage in the CSV (0-indexed). |
| `<csv_step>` | Temporal step size between CSV samples. |
| `<start_time>` | Time to start reading the recording from. |
| `<stabilization_time>` | Initial time to let the models stabilize before recording. |
| `<observation_time>` | Time used to compute the base statistics of the signal for the scaling. |
| `<syn_component>` | Synaptic component to optimize (0 = fast, 1 = slow, 2 = both). |
| `<subsampling>` | Subsampling factor for the output CSV. |
| `<params_yaml_path>` | Path to the input YAML file with synapse parameters. |
| `<output_csv_path>` | Path for the output CSV to store the signals. |


### Main Requirements

| Requirement | Description | Version |
|---|---|---|
| [Neun](https://github.com/GNB-UAM/Neun/tree/437c5b95898a0542f2c96a5344856d8dac12ad52) | Neuronal and synapse model library to build dynamical systems | commit `437c5b9` |
| [KFR](https://github.com/kfrlib/kfr/releases/tag/7.0.1) | Digital signal processing library (low-pass filters like Butterworth, vectorized operations) | 7.0.1 |
| [yaml-cpp](https://github.com/jbeder/yaml-cpp/releases/tag/yaml-cpp-0.9.0) | YAML file I/O library (for the input result parameters) | 0.9.0 |
