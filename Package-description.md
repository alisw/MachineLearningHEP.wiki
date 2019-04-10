# Analysis package description: 

- Tree to Pandas DataFrame conversion
- Skimming : dataframes are selected according to good run list, event selection, minimum pT
- Optimization: 
  - a subset of the MC and data are merged and used to optimise the selection strategy. For the ML optimization, the signal is taken from MC and the background from data side-bands. 
  - Trained models are saved and made available for analysis 
- Model testing on data/MC:
  - The unmerged dataframes are processed. Candidates are selected according to standard analysis cuts or according to a loose cut on ML probability
  - Merged dataframes are created with candidates selected by the standard analysis or the ML probability
- Invariant mass and efficiency building:
  - On the small skimmed dataset, invariant mass spectra and efficiency plots are created and stored in the same ROOT format as the regular task output (AnalysisResults.root)