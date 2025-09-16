# Installation

> [!IMPORTANT]  
This repository has been built using **Python 3.10** which is currently the only version compatible with this library.

It is highly recommended to create a virtual environment to install this library so all the dependencies are isolated from the system. Make sure virtualenv is already installed in your system:

```bash
pip install virtualenv
```

To create a virtual environment and activate it please type:

```bash
python3.10 -m venv runtime-env
source runtime-env/bin/activate
```

To install the dependencies needed for this project, move to the main project folder and install the libraries described in [requirements.txt](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/requirements.txt) by typing:

```bash
cd /path/to/device-runtime-py
pip install -r requirements.txt
```

The library can also be built by executing the [setup.py](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/setup.py) file.

To install the library in the virtual environment that is currently activated please type:

```bash
pip install dist/cognit-0.0.0.tar.gz
```

# Configuration

To start the commun

