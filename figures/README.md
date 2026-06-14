# Generated plots and exported diagrams

All figures are generated via scripts or exported from Draw.io/PlantUML sources.

## Hindmarsh-Rose neuron

![hindmarsh-rose_modified](hindmarsh-rose_modified.png)

## Offline implementation

In this implementation, the bayesian optimization (BO) searched for **both components of the synaptic current** (fast and slow).

### Diagrams

The following diagram shows the **interaction of the neurons** in this implementation:

![esquema_neuronas_offline](esquema_neuronas_offline.png)

### Searching phase

![offline_syn_i_phase](offline_syn_i_phase.png)

![bo_history_offline_syn_i_phase_acc_max](bo_history_offline_syn_i_phase_acc_max.png)

![bo_history_offline_syn_i_phase_avg_scores](bo_history_offline_syn_i_phase_avg_scores.png)

![bo_history_offline_syn_i_phase_scores](bo_history_offline_syn_i_phase_scores.png)

![bo_history_offline_syn_i_phase_ard_lss](bo_history_offline_syn_i_phase_ard_lss.png)

### Searching antiphase

![offline_syn_i_antiphase](offline_syn_i_antiphase.png)

![bo_history_offline_syn_i_antiphase_acc_max](bo_history_offline_syn_i_antiphase_acc_max.png)

![bo_history_offline_syn_i_antiphase_avg_scores](bo_history_offline_syn_i_antiphase_avg_scores.png)

![bo_history_offline_syn_i_antiphase_scores](bo_history_offline_syn_i_antiphase_scores.png)

![bo_history_offline_syn_i_antiphase_ard_lss](bo_history_offline_syn_i_antiphase_ard_lss.png)

## Online/RTXI implementation

In this implementation, the BO searched for **one component of the synaptic current in one direction and the other one in the other** (the fast one in one direction and the slow one in the other).

### Diagrams

The following diagram shows the **interaction of the neurons** in this implementation:

![esquema_neuronas_online](esquema_neuronas_online.png)

The following diagram shows the **modules** and their **connections** in this implementation for experiments between **two** modified Hindmarsh-Rose **model neurons**:

![esquema_modulos_online_modelo](esquema_modulos_online_modelo.png)

The following diagram shows the **modules** and their **connections** in this implementation for experiments between a modified Hindmarsh-Rose **model neuron and a live neuron**:

![esquema_modulos_online_viva](esquema_modulos_online_viva.png)

![diagrama_flujo_normal_inicio](diagrama_flujo_normal_inicio.png)

![diagrama_flujo_normal_BO](diagrama_flujo_normal_BO.png)

![diagrama_flujo_normal_fin](diagrama_flujo_normal_fin.png)

![diagrama_flujo_interrupcion_deteccion](diagrama_flujo_interrupcion_deteccion.png)

![diagrama_flujo_interrupcion_finalizacion](diagrama_flujo_interrupcion_finalizacion.png)

### Searching phase

![rtxi_syn_model_ifast_islow_phase](rtxi_syn_model_ifast_islow_phase.png)

![bo_history_rtxi_syn_model_ifast_islow_phase_acc_max](bo_history_rtxi_syn_model_ifast_islow_phase_acc_max.png)

![bo_history_rtxi_syn_model_ifast_islow_phase_scores](bo_history_rtxi_syn_model_ifast_islow_phase_scores.png)

![bo_history_rtxi_syn_model_ifast_islow_phase_ard_lss](bo_history_rtxi_syn_model_ifast_islow_phase_ard_lss.png)

### Searching antiphase

![rtxi_syn_model_ifast_islow_antiphase](rtxi_syn_model_ifast_islow_antiphase.png)

![bo_history_rtxi_syn_model_ifast_islow_antiphase_acc_max](bo_history_rtxi_syn_model_ifast_islow_antiphase_acc_max.png)

![bo_history_rtxi_syn_model_ifast_islow_antiphase_scores](bo_history_rtxi_syn_model_ifast_islow_antiphase_scores.png)

![bo_history_rtxi_syn_model_ifast_islow_antiphase_ard_lss](bo_history_rtxi_syn_model_ifast_islow_antiphase_ard_lss.png)
