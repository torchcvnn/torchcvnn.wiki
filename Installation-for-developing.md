To install when developing the library, within a virtual environment, you can either use `pip` or `uv` :

**Using pip**

```
git clone git@github.com:torchcvnn/torchcvnn.git
python3 -m venv torchcvnn-venv
source torchcvnn-venv/bin/activate
python -m pip install -e torchcvnn
```

This will install torchcvnn in developer mode. 

**Using uv**


**Using pip**

```
git clone git@github.com:torchcvnn/torchcvnn.git
uv --python 3.11 venv torchcvnn-venv
source torchcvnn-venv/bin/activate
uv pip install -e torchcvnn
```
