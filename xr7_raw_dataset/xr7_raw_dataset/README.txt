XR7 simulated raw dataset
=========================

Important
---------
This folder contains *synthetic raw data* generated from the manuscript's reported tables,
sample sizes, and indicator definitions. It is designed for reproducibility testing, method
demonstration, and reviewer-facing supplemental packaging.

It is NOT the authors' true measured laboratory raw data.

Source mapping
--------------
The simulation was constrained by the uploaded manuscript:
- Table 2: sample groups and sample sizes
- Table 3: algorithm runtime benchmarks
- Table 4: target-prediction evaluation metrics
- Table 5: federated learning node-scale behavior
- Table 6: gene editing indicators
- Table 7: photosynthesis/light-response indicators
- Table 8: metabolic flux indicators
- Tables 9-11: economic indicators

File list
---------
01_algorithm_raw_samples.csv
    Row-level simulated omics / reactor-condition samples (n=39,700).
02_algorithm_runtime_benchmarks.csv
    Repeated runtime benchmark runs for Table 3.
03_target_prediction_runs.csv
    Repeated evaluation runs for Table 4.
04_federated_learning_rounds.csv
    Repeated federated-learning round summaries for Table 5.
05_gene_editing_replicates.csv
    Replicate-level gene editing and expression measurements.
06_photosynthesis_light_response.csv
    Replicate-level light-intensity response data for wild-type and quantum strains.
07_metabolic_flux_replicates.csv
    Replicate-level metabolite flux data.
08_economic_cost_breakdown.csv
    Monthly repeated unit-cost observations by strain and cost category.
09_scale_up_roi.csv
    Scenario-level scale-up economic observations.
10_lifecycle_benefits_20y.csv
    Yearly 20-year lifecycle panel reconstructed to sum to manuscript totals.
manuscript_table_*.csv
    Direct CSV exports of manuscript tables for reference.

Recommended use
---------------
1. Use the five Python scripts in the code zip to regenerate these files.
2. Treat these data as raw-level simulation data aligned to the manuscript.
3. If you later want, the same framework can be extended into:
   - train/validation/test splits
   - figure reproduction scripts
   - supplementary Excel workbook
   - statistical test outputs
