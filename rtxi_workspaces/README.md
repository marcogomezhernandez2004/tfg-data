# RTXI workspace configurations

**RTXI 2.3 workspace configuration files** (`.set`) used to perform the online bayesian optimization of the synapse parameters (also works as a normal synapse module after the optimization). Each file stores the modules with their parameters and connections. They implement the **bidirectional** synapse between **two modified Hindmarsh-Rose model neurons**, with only the **slow component** of the current **in one direction** and the **fast** one **in the other**.

| File | Description |
|---|---|
| `ifast_islow_phase.set` | Workspace for searching the parameters that cause **phase** with the optimization. |
| `ifast_islow_antiphase.set` | Workspace for searching the parameters that cause **antiphase** with the optimization. |

### Required modules

To load either of these files, the following modules must be installed in RTXI (in addition to the basic RTXI modules):

- `bidirectional_chemical_synapse_BO` (from [tfg-code](https://github.com/marcogomezhernandez2004/tfg-code))
- `rthybrid_burst_analysis` (from [rthybrid-for-rtxi](https://github.com/GNB-UAM/rthybrid-for-rtxi/tree/f13a015084b9819a02663833aaccbc8e86d36161))
- `rthybrid_hindmarsh_rose_1984_neuron` (from [tfg-code](https://github.com/marcogomezhernandez2004/tfg-code))

### Modules and connections schema

![esquema_modulos_online_modelo](../figures/esquema_modulos_online_modelo.png)
