#### matplotlib 

You will get this error when running this basic code example: https://matplotlib.org/stable/tutorials/pyplot.html#introduction-to-pyplot 
```
(.venv) atr@u24clean:~/src/python-fio-automation$ python3
Python 3.12.3 (main, Apr 10 2024, 05:33:47) [GCC 13.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import matplotlib.pyplot as plt
>>> plt.plot([1, 2, 3, 4])
[<matplotlib.lines.Line2D object at 0x7f8fcd70f740>]
>>> plt.ylabel('some numbers')
Text(0, 0.5, 'some numbers')
>>> plt.show()
<stdin>:1: UserWarning: FigureCanvasAgg is non-interactive, and thus cannot be shown
>>> matplotlib.get_backend()
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
NameError: name 'matplotlib' is not defined
>>> import matplotlib
>>> matplotlib.get_backend()
'agg'
>>> 
```
***<stdin>:1: UserWarning: FigureCanvasAgg is non-interactive, and thus cannot be shown*** 
Source: https://pyimagesearch.com/2015/08/24/resolved-matplotlib-figures-not-showing-up-or-displaying/ and https://stackoverflow.com/questions/77507580/userwarning-figurecanvasagg-is-non-interactive-and-thus-cannot-be-shown-plt-sh 

Install the following packages: 
```
sudo apt get install tcl-dev tk-dev  python3-tk PyQt6
```
```
# login with X forwarding 
ssh -X 
```
Then it should work out. 

There seems to be further issues in the parsing script with like: 
```
Exception in Tkinter callback
Traceback (most recent call last):
  File "/home/atr/src/python-fio-automation/.venv/lib/python3.12/site-packages/matplotlib/texmanager.py", line 250, in _run_checked_subprocess
    report = subprocess.check_output(
             ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/subprocess.py", line 466, in check_output
    return run(*popenargs, stdout=PIPE, timeout=timeout, check=True,
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/subprocess.py", line 548, in run
    with Popen(*popenargs, **kwargs) as process:
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/usr/lib/python3.12/subprocess.py", line 1026, in __init__
    self._execute_child(args, executable, preexec_fn, close_fds,
  File "/usr/lib/python3.12/subprocess.py", line 1955, in _execute_child
    raise child_exception_type(errno_num, err_msg, err_filename)
FileNotFoundError: [Errno 2] No such file or directory: 'latex'
```
I am going to ignore debugging this as the target in the VM is PDF output type. But seems like I need to install the latex distribution which is not needed, [here](https://stackoverflow.com/questions/54477891/filenotfounderror-errno-2-no-such-file-or-directory-latex-latex-python). OK found the culprit, it was type-1 font fixes: 
```
# Switch to Type 1 Fonts.
#matplotlib.rcParams['text.usetex'] = True
#plt.rc('font', **{'family': 'serif', 'serif': ['Times']})
```


#### How to generate timestamps 
https://strftime.org/
```
>>> from datetime import datetime
>>> datetime.today().strftime('%Y-%m-%d')
'2021-01-26'

>>> datetime.today().strftime('%Y-%m-%d %H:%M:%S')
'2021-01-26 16:50:03'
```

#### Python string formatting 
  * https://realpython.com/python-f-strings/
  * https://realpython.com/python-print/ 
  * https://docs.python.org/3/tutorial/introduction.html 

## July 19th 

Following the instructions from https://github.com/stonet-research/icpe24_io_scheduler_study_artifact/blob/main/fig-1-samsung-baseline/qd_iops_vary_bs.py then ran into the issues externally managed issue [error: externally-managed-environment](https://stackoverflow.com/questions/75602063/pip-install-r-requirements-txt-is-failing-this-environment-is-externally-mana)

```
error: externally-managed-environment

× This environment is externally managed
╰─> To install Python packages system-wide, try apt install
python3-xyz, where xyz is the package you are trying to
install.

If you wish to install a non-Debian-packaged Python package,
create a virtual environment using python3 -m venv path/to/venv.
Then use path/to/venv/bin/python and path/to/venv/bin/pip. Make
sure you have python3-full installed.

If you wish to install a non-Debian packaged Python application,
it may be easiest to use pipx install xyz, which will manage a
virtual environment for you. Make sure you have pipx installed.

See /usr/share/doc/python3.11/README.venv for more information.

note: If you believe this is a mistake, please contact your 
Python installation or OS distribution provider. You can override 
this, at the risk of breaking your Python installation or OS, 
by passing --break-system-packages.
hint: See PEP 668 for the detailed specification.
```

Solution is to setup the [venv](https://docs.python.org/3/library/venv.html) and use that, see [this](https://stackoverflow.com/questions/75602063/pip-install-r-requirements-txt-is-failing-this-environment-is-externally-mana). Sequence of commands: 
```
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

sudo access issue https://discuss.python.org/t/using-sudo-inside-venv/29148/2 (take the full path) 

```
(.venv) $ which python3 
/home/atr/src/.venv/bin/python3
(.venv) $ sudo which python3 
/usr/bin/python3
(.venv) $ sudo .venv/bin/python3 test.py -r --fio ~/src/fio/fio --dev /dev/nvme0n1
```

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