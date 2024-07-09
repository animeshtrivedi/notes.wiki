## New topic ... 

## python-fio workflow 

Regarding how to use Python for fio and plotting, I have a couple of general pointers.

#### Packaging/dependencies
I make use of venv, https://packaging.python.org/en/latest/guides/installing-using-pip-and-virtual-environments/. This ensures pip3 only installs packages locally. For each Python project I first setup venv within the top-level of the repository:
```
python3 -m venv .venv
echo .venv >> .gitignore # Should be in the ignore to prevent pushing a vm to git
```
Whenever, you then want to work on the project, you first type (can be automated with direnv):

```
source ./venv/bin/activate
```

You can move your locally installed packages to a dependency file with:
```
pip3 freeze > requirements.txt
```
And install them with:
```
pip3 install -r requirements.txt
```
All other "suggested" alternatives like `poetry` and  `pipenv` are slow, made for production software and break every single month.

#### Mandatory packages required for a good experience
```
pip3 install matplotlib numpy notebook
```

Matplotlib is the standard for plotting (https://matplotlib.org/, a good addition is [Seaborne](https://seaborn.pydata.org/))
Numpy installs the standard numerics/data structures library used in data science (https://numpy.org/, a friendlier interface on top is https://pandas.pydata.org/). Notebook installs Jupyter (https://docs.jupyter.org/en/latest/)

#### How to read a json file
```
import json

with open('fio_data.json') as f:
    d = json.load(f)
    print(d)
```
#### How to use matplotlib
The default guide is alright: https://matplotlib.org/stable/users/explain/quick_start.html

#### How to use notebooks
If notebooks or jupyter lab is installed, you can type in the terminal:
```
jupyter notebook
```
It should automatically open your browser.