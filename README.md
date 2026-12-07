# reproducibility_template

Original_Paper: 
- PDF of Salomons et al., 2026
  
Data Folder:
- RawData.xlsx downloaded from supplementary material of Salomons et al., 2026
- CleanedData.xlsx modification of RawData.xlsx with ID matching from a non-public sheet
- Cleaned Tests Folder with separate .csv files for each task from CleanedData.xlsx
- data_dictionary.numbers for binary tests and unsolvable test measures
- sim_results_91.csv and sim_results_1000.csv with results from simulations

Writeup Folder:
- Reproducibility Report Template.qmd with write-up and code
- Reproducibility-Report-Template.pdf rendered version of Reproducibility Report Template.qmd
- Images Folder with saved .png files from Reproducibility Report Template.qmd
  - Fig2.png reproduction of Figure 2
  - og_vis.png reproduction of binary tests from Figure 2
  - sim_vis.png recreation of Figure 2 using simulated data (N = 1000)
  - curves_plot.png curves for age × task interaction (m1)
  - forest_plot.png odds ratio (OR) per week and 95% CI
  - pariwise_heatmap.png Tukey-adjusted pairwise comparisons of tasks
  - power_runs_plot.png power visualization at N = 91, 1000
