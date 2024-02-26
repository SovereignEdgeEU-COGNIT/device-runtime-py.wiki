# What type of functions could I offload?
### [version in 'main' branch as of end 2023] [version: 07a4963](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/commit/07a4963e95a7c767a44d09480eebc0f2150379e2)
- As it can be checked in [this example](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/examples/minimal_offload_sync.py#L18) the functions that are offloaded to the SR are with no dependencies.
- Dependency management in the FaaS environment is yet to be defined, either to be done through flavours that might establish the environment needed for the function or by any other means.
- The management of dependencies is handled in [this module](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/main/cognit/modules/_faas_parser.py#L16), for now all dependencies present in the example script are flushed from the function that's going to be offloaded, for the sake of current SR sanity.

## How to manage third party dependencies for my functions?
Here
