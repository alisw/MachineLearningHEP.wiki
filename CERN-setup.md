## Usage of common installation of prerequisites

- If you do not use `direnv` yet, add the following to your `.bashrc`/`.zshrc`/...
  ```bash
  eval "$(direnv hook $SHELL)"
  ```

- Reopen your shell or source the respective rcfile.

- Add a file .envrc with the following content in the root directory of `mlhep` (you might want to start from a fresh clone):
  ```bash
  layout python /home/jklein/sw/pyenv/versions/3.10.14/bin/python3
  path_add PYTHONPATH /home/jklein/sw/root/install/lib
  PATH_add /home/jklein/sw/root/install/bin
  path_add LD_LIBRARY_PATH /home/jklein/sw/root/install/lib
  path_add LD_LIBRARY_PATH /home/jklein/sw/RooUnfold/install/lib
  ```

- Change to the root directory of `mlhep` and run:
  ```bash
  direnv allow
  ```

- Install required python packages and development version of `mlhep` using:
  ```bash
  pip install -r requirements.txt
  pip install -e .
  ```

- Have fun!