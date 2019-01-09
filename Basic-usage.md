# Running with defaults
After having [installed](https://github.com/ginnocen/MachineLearningHEP/wiki/Installation) the package, you can run the entire machinery with its default settings via
```bash
ml-doclassification-regression
```
**NOTE** You need to run inside the directory $REPO/machine_learning_hep since there are still some hard-coded links especially to data files which will be changed.

The `--help` flag shows everything which can be configure or requested from the command line
```bash
usage: ml-doclassification-regression [-h] [-c CONFIG]
                                      [--dump-default-config DUMP_DEFAULT_CONFIG]
                                      [--debug] [--logfile LOGFILE]

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        config YAML file, do -d <path> to get YAML file with
                        defaults at <path>
  --dump-default-config DUMP_DEFAULT_CONFIG
                        get default YAML config file
  --debug               turn in debug information
  --logfile LOGFILE     specify path to log file
```

If you want to inspect the configuration defaults and dump them as a YAML file you can do so 
```bash
ml-doclassification-regression --dump-default-config default.yaml
```
where `$DEFAULT_YAML` is the path to the file which will be created. It will look like
```yaml
activate_keras: 0
activate_scikit: 0
activate_xgboost: 1
applytodatamc: 1
case: Lc
doROC: 1
doboundary: 1
docorrelation: 0
docrossvalidation: 1
dogridsearch: 0
doimportance: 1
dolearningcurve: 1
dopca: 0
dopltregressionxy: 0
dostandard: 0
dotesting: 1
dotraining: 1
loadsampleoption: 1
mlsubtype: HFmeson
mltype: BinaryClassification
ncores: -1
nevt_bkg: 1000
nevt_sig: 1000
nkfolds: 5
rnd_shuffle: 12
rnd_splt: 12
test_frac: 0.2
var_skimming:
- pt_cand_ML
varmax:
- 4
varmin:
- 2
```

# Changing parameters on-the-fly
If you want to tweak parameters (e.g. you are developing and testing) you can first dump the default configuration as explained above and then change the parameters you want. If that's done, do
```bash
ml-doclassification-regression -c default.yaml
```
in which case the parameters are read from the input.

**NOTE** There are some dependencies e.g. "dotesting" without running "dortaining" before doesn't make sense but it is not caught yet. Activating/deactivating models or en-/disabling "dogridsearch" is completely fine. Also, stick to the value types in the config. For instance don't put a scalar for "varmax" since this is a list. The configuration will become much more safe in January next year.