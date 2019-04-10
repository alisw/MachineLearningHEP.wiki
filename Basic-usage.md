> # Running with defaults

> After having [installed](https://github.com/ginnocen/MachineLearningHEP/wiki/Installation) the package, some default data can be obtained first to be run over. Run
```
ml-get-data
```
which downloads the data to `~/.machine_learning_data` occupying roughly 500 MB. 
Then you can run the entire machinery with its default settings via
```bash
ml-doclassification-regression
```

# Further command line arguments

There are a few optional command line argument
```bash
usage: ml-doclassification-regression [-h]
                                      [--dump-default-config DUMP_DEFAULT_CONFIG]
                                      [--dump-default-models DUMP_DEFAULT_MODELS]
                                      [-c LOAD_RUN_CONFIG]
                                      [-m LOAD_MODEL_CONFIG] [--debug]
                                      [--logfile LOGFILE]
```

# Logging

Logging in the terminal is always enabled. Additional debug information can be obtained with the `--debug` flag. The logging can also be written to a file via `--logfile $LOGFILE`.

# Inspect default settings

E. g. if you want to inspect the configuration defaults and dump them as a YAML file you can do so 
```bash
ml-doclassification-regression --dump-default-config $DEFAULT_YAML
```
where `$DEFAULT_YAML` is the path to the file which will be created. It will look like
```yaml
activate_models:
  BinaryClassification:
    keras:
      simple_one_layer_binary_class: false
      simple_two_layer_binary_class: true
    scikit:
      adaboost_classifier: true
      decision_tree_classifier: true
      random_forest_classifier: true
    xgboost:
      xgboost_classifier: true
  Regression:
    scikit:
      lasso: true
      linear_regression: true
      ridge: true
applytodatamc: true
binmax: 4
binmin: 2
case: Lc
doROC: true
doboundary: true
docorrelation: false
docrossvalidation: true
dogridsearch: false
doimportance: true
dolearningcurve: true
dopca: false
dopltregressionxy: false
dosignifopt: false
dostandard: false
dotesting: true
dotraining: true
loadsampleoption: true
mlsubtype: HFmeson
mltype: BinaryClassification
ncores: -1
nevt_bkg: 1000
nevt_sig: 1000
nkfolds: 5
rnd_shuffle: 12
rnd_splt: 12
test_frac: 0.2
```

# Changing parameters on-the-fly

## Run configuration

If you want to tweak steering parameters (e.g. you are developing and testing) you can first dump the default configuration as explained above and then change the parameters you want. If that's done, do
```bash
ml-doclassification-regression -c default.yaml
```
in which case the parameters are read from the input.

**NOTE** There are some dependencies e.g. "dotesting" without running "dortaining" before doesn't make sense but it is not caught yet. Activating/deactivating models or en-/disabling "dogridsearch" is completely fine. Also, stick to the value types in the config. For instance don't put a scalar for "varmax" since this is a list. The configuration will become much more safe in January next year.

## Model parameters

It is also possible to change some model parameters. First, get the model configuration with
```bash
ml-doclassification-regression --dump-default-models $DEFAULT_MODELS
```
In `$DEFAULT_MODELS` all parameters which can be changed are listed. After applying the desired changes and assuming the new model file is $MODELS run
```bash
ml-doclassification-regression -m $MODELS
```

The arguments `-c` and `-m` work together or alone.
