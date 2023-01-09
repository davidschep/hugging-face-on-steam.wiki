### Running files at different levels
Run `pip install -e .` in root to setup __init__ files (or `conda develop .`).
`pip install -r requirements.txt`

Run files from root folder such as `python .\src\models\train_model.py`.

### WSL
```
sudo bash
cd /mnt/d/GoodSync/edu_DTU/MLOPS/hugging-face-on-steam-fork
make data  # runs the make_dataset.py file, try it!
make clean  # clean __pycache__ files
make requirements  # install everything in the requirements.py file
```

### Code Checking
```
pip install flake8 isort mypy

flake8 .      check for style guide
isort .       check imports
mypy file.py  check data types (Typing)
```

### DVC
TODO: implement DVC for project, https://skaftenicki.github.io/dtu_mlops/s2_organisation_and_version_control/dvc.html

