# How to define Serverless runtime (SR) configuration from user's application?
* From user's standpoint, when defining the FaaS flavour to be used for the SR that is going to be deployed within COGNIT, the user can do that as it's shown in [this example code](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/examples/minimal_offload_sync.py#L24):
```
# Configure the Serverless Runtime requeriments
sr_conf = ServerlessRuntimeConfig()
sr_conf.name = "Example Serverless Runtime"
sr_conf.scheduling_policies = [EnergySchedulingPolicy(50)]
sr_conf.faas_flavour = "Energy"
```
Being,
* **sr_conf.name**, the one given to the SR that's going to be deployed. 
* **sr_conf.scheduling_policies**, a list of policies that can apply to the deployment of the SR about to be deployed, which can be set as specified in the example by default. 
* **sr_conf.faas_flavour**, the FLAVOUR that user wants to use for its deployment (The available Flavours can be checked in Templates -> Services within the Testbed's Dashboard), in principle each UC has its own Flavour (or Service template) defined in the Testbed, being _"Energy"_, _"SmartCity"_, _"Cybersec"_ and _"Nature"_ the ones that are to be used.  