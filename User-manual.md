# Installation

> [!IMPORTANT]  
This repository has been built using **Python 3.10** which is currently the only version compatible with this library.

It is highly recommended to create a virtual environment to maintain the dependencies isolated from the system. First of all, make sure virtualenv is already installed in your system:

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

Following this method, the library could only be used within the repository folder. Therefore, it is better to included as a library in the virtual environment.

To install the library COGNIT library in the virtual environment, excute the [setup.py](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/setup.py) file. 

```bash
python setup.py sdist
```

Then, it can be installed in the virtual environment that is currently activated please type:

```bash
pip install dist/cognit-0.0.0.tar.gz
```

Dependencies will also be installed during this step. By installing the COGNIT library in the virtual environment, it can be imported in any location while the virtual environment remain activated.

# Configuration

So the library manages to communicate effectively with the COGNIT framework, a configuration file has to be provided to the DeviceRuntime class when is instantiated. 

Please create a .yaml file with the following structure:

```yaml
api_endpoint: "Cognit_Frontend_URL"
credentials: "user:password"
```

An example of configuration file can be also found [here](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/cognit/test/config/cognit_v2.yml)

Once the configuration file is created, provide its path to the DeviceRuntime class. The following example explains how to instantiate correctly a DeviceRuntime by providing a configuration file:

```python
from cognit import device_runtime

my_device_runtime = device_runtime.DeviceRuntime("./examples/cognit-template.yml")
```
