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

So the library manages to communicate effectively with the COGNIT framework, a configuration file has to be provided to the DevieRuntime class when is instantiated. 

Please create a .yaml file with the following structure:

```yaml
api_endpoint: "Cognit_Frontend_URL"
credentials: "user:password"
```

An example of configuration file can be also found [here](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/cognit/test/config/cognit_v2.yml)

Once the configuration file is created, provide its path to the DeviceRuntime. The following example provides an example of how to instantiate correctly a DeviceRuntime by providing a configuration file:

```python
from cognit import device_runtime

my_device_runtime = device_runtime.DeviceRuntime("./examples/cognit-template.yml")
```
