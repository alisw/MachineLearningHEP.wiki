## Intro
This package is meant to run fast parallel analysis and machine learning optimization using modern servers with Python and Pandas. In order to start your analysis you need a list of unmerged flat ROOT TTrees for data and MC. For full compatibility, it is recommended to produce your TTrees using the same format presented in https://github.com/ginnocen/ALICETreeCreator. The TTrees have be saved in a folder preserving the standard Grid 
folder structure (E.g.production/child_1/0001/AnalysisResults.root).

In this tutorial we will go step by step through the package and you will learn the main functionalities and how to run a real optimization on a small dataset.

## General introduction: 

The package performs the following operations: 

- **Conversion**: the flat ROOT TTrees are converted into Pandas Dataframes saved in a pickle format. 
- **Skimming** : a layer of selection is used to select your candidates according to a given variable. If you want to do a cross section measurement vs pT you will have to indicate the name of the pT variable and the pT ranges you want to consider.
- **ML files creation**: a subset of the MC and data are merged and used to optimise the selection strategy. For the ML optimization, the signal is taken from MC and the background from data side-bands. 
- **Optimisation**: selection strategy is optimised using recent ML algorithms from SciKit, XGBoost, Keras. 
Trained models are saved and made available for analysis 
- **Model application on data and MC**: unmerged dataframes are processed. Candidates are selected according to standard analysis cuts or according to a loose cut on ML probability
- **Data merging**: Merged dataframes are created with candidates selected by the standard analysis or the ML probability
- **Invariant mass and efficiency building**: On the merged dataset, invariant mass spectra and efficiency plots are created and stored in the same ROOT format as the regular task output (AnalysisResults.root)


## General structure: 
To run the package on any analysis you have to configure two databases:
- [default_complete.yaml](https://github.com/ginnocen/MachineLearningHEP/blob/master/machine_learning_hep/default_complete.yaml) is used to activate or deactivate a given step in the analysis chain (conversion, skimming, optimization). The first entry od the database also specify which analysis you want to perform (default is LcpK0s_multiplicity_test). More details how to configure this database can be found [here](https://github.com/ginnocen/MachineLearningHEP/wiki/defaultdatabase) 
- [database_ml_parameters_**case**.yml](https://github.com/ginnocen/MachineLearningHEP/blob/master/machine_learning_hep/data/database_ml_parameters_LcpK0s_multiplicity_test.yml): is the database (one for each analysis) that contains all the parameters used for running the analysis. If you want to include a brand new analysis you will have to create a new file of this type where you will store all the important parameters of your analysis. More details how to configure this database can be found [here](https://github.com/ginnocen/MachineLearningHEP/wiki/configurationdatabase) 


## How to run it: 
Once you have configured both the databases you simply run the following script interactively [do_entire_analysis.py](https://github.com/ginnocen/MachineLearningHEP/blob/master/machine_learning_hep/do_entire_analysis.py) as:

```
python do_entire_analysis.py
``` 
from the directory MachineLearningHEP/machine_learning_hep