# Generated plots and exported diagrams

All the plots are generated via Python scripts and the diagrams via Draw.io/PlantUML sources (PlantUML ones generate the flowcharts, and Draw.io the other schemas).

## Hindmarsh-Rose neuron

The following plot shows the behavior of the modified Hindmarsh-Rose model neuron.

![hindmarsh-rose_modified](hindmarsh-rose_modified.png)

## Offline implementation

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
