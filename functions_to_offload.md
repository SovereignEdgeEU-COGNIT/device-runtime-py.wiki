# What type of functions could I offload?
### [version in 'main' branch as of end 2023] [version: 07a4963](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/commit/07a4963e95a7c767a44d09480eebc0f2150379e2)
- As it can be checked in [this example](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/examples/minimal_offload_sync.py#L18) the functions that are offloaded to the SR are with no dependencies.
- Dependency management in the FaaS environment is yet to be defined, either to be done through flavours that might establish the environment needed for the function or by any other means.
- The management of dependencies is handled in [this module](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/cognit/modules/_faas_parser.py#L16), for now all dependencies present in the example script are flushed from the function that's going to be offloaded, for the sake of current SR sanity.

## How to manage third party dependencies for my functions?
In case the user wants to use third party libraries un the user application, these are the steps to be followed:
### A) Import the dependency you need in the device-runtime-py virtual environment:
```
$ source serverless-env/bin/activate 
(serverless-env) $ 
(serverless-env) $ pip install pandas
Collecting pandas
  Downloading pandas-2.2.1-cp310-cp310-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (13.0 MB)
     |████████████████████████████████| 13.0 MB 935 kB/s            
Requirement already satisfied: numpy<2,>=1.22.4 in ./serverless-env/lib/python3.10/site-packages (from pandas) (1.26.4)
Collecting tzdata>=2022.7
  Downloading tzdata-2024.1-py2.py3-none-any.whl (345 kB)
     |████████████████████████████████| 345 kB 21.6 MB/s            
Collecting python-dateutil>=2.8.2
  Using cached python_dateutil-2.8.2-py2.py3-none-any.whl (247 kB)
Collecting pytz>=2020.1
  Downloading pytz-2024.1-py2.py3-none-any.whl (505 kB)
     |████████████████████████████████| 505 kB 29.6 MB/s            
Requirement already satisfied: six>=1.5 in ./serverless-env/lib/python3.10/site-packages (from python-dateutil>=2.8.2->pandas) (1.16.0)
Installing collected packages: tzdata, pytz, python-dateutil, pandas
Successfully installed pandas-2.2.1 python-dateutil-2.8.2 pytz-2024.1 tzdata-2024.1
```
## B) Install the dependency in the virtual environment of the Flavour you are using. For that, there are two options;
### B.1) Install it through the start script of the Context of the Flavour's VM template (Simple solution):

Click on Templates -> VMs -> Select the template your flavour is using. <br>
Click on Update, on the following screen:
![cognit_DR-PY_docs_vm_template](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/assets/5037825/ff870a81-6983-4a3d-b0fb-37991f79a5e2)

Go to 'Context' tab, and in the 'start script' box, add the command shown in the next picture, replacing pandas, with the dependency(ies) you want to add. (* Please note that this needs to be done right after the virtual environment gets activates with the `source` command)
![cognit_DR-PY_docs_context](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/assets/5037825/c0a7d1df-7a69-48ce-bf55-84ecc9fb3c75)

### B.2) Install it/them in the image of the flavour you are using (Complex solution) <br> [* be aware that you will need privileged user permissions to perform many of these actions]:
- First of all, you need to create a SR of the Flavour you are trying to modify, through the Device Runtime library or using the COGNIT dashboard. <br>
- Go to `cd /root/serverless-runtime`, and activate the virtual environment in that folder: `source serverless-env/bin/activate`. <br>
You can perform the installation of the dependency(ies) you need, such as:
```
pip install pandas
```
- Once this is done, you can save the VM instance's current state as an image within Cognit:
First, save the current instance's image clicking on Instances -> VMs -> Click on the instance where you performed the changes, <br>
Once you are in the VM instance info screen, go to the Storage tab, and click on the little floppy disk icon, as shown in:
![cognit_DR-PY_docs_vm_inst_storage](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/assets/5037825/510878b4-a0b9-4aa6-8a12-4e85f807d45c)

- asd
