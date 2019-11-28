### Optimization example on aliceml

## Connect to aliceml
```
ssh -Y <yourusername>@aliceml
```

## Create the virtual environment and download the software(to be done only once)
```
ml-create-virtualenv
ml-activate-virtualenv
ml-activate-alilocal
ml-activate-root
```
Now clone the repository in your home directory:
```
git clone https://github.com/ginnocen/MachineLearningHEP.git
```
Install the needed packages (do it from your home directory:
```
cd MachineLearningHEP
pip3 install -e .
```
Install additional packages not installed automatically:
```
pip3 install root-numpy
```
## Load the virtual environment (to be done every thing you connect to the server)
```
  ml-activate-virtualenv

```
