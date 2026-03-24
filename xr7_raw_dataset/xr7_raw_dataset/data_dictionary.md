# Data dictionary

## 01_algorithm_raw_samples.csv
- `sample_id`: unique row id
- `sample_group`: manuscript group name
- `label`: simulated positive/negative target
- `co2_partial_pressure_ppm`: reactor CO2 partial pressure
- `light_intensity_umol_m2_s`: light intensity
- `temperature_c`: reactor temperature
- `ph`: medium pH
- `rubisco_activity_u_mg`: simulated Rubisco activity
- `psii_quantum_yield`: PSII quantum yield proxy
- `atp_nadph_ratio`: energy-balance ratio
- `carboxysome_integrity_index`: structural integrity proxy
- `electron_transfer_rate_mmol_gdcw_h`: electron transfer rate
- `cry1_expression_fc`, `psaB_expression_fc`, `ndhF3_expression_fc`: expression fold-change proxies
- `ru_bp_mmol_gdcw_h`, `pga_3_mmol_gdcw_h`, `glycerate_mmol_gdcw_h`, `ribulose_5p_mmol_gdcw_h`, `pyruvate_mmol_gdcw_h`: metabolite flux proxies
- `omics_pc_1` ... `omics_pc_8`: latent omics principal components

## 02_algorithm_runtime_benchmarks.csv
Repeated runs aligned to manuscript Table 3.

## 03_target_prediction_runs.csv
Repeated algorithm-evaluation runs aligned to manuscript Table 4.

## 04_federated_learning_rounds.csv
Federated-learning round summaries aligned to manuscript Table 5.

## 05_gene_editing_replicates.csv
Gene target replicate measurements aligned to manuscript Table 6.

## 06_photosynthesis_light_response.csv
Replicate measurements across light intensity and strain aligned to manuscript Table 7.

## 07_metabolic_flux_replicates.csv
Metabolite flux replicate measurements aligned to manuscript Table 8.

## 08_economic_cost_breakdown.csv
Repeated unit-cost observations aligned to manuscript Table 9.

## 09_scale_up_roi.csv
Scale-up scenario observations aligned to manuscript Table 10.

## 10_lifecycle_benefits_20y.csv
20-year panel aligned to manuscript Table 11 totals.
