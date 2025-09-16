# Class: DeviceRuntime

Class to manage the **Device Runtime**.  
It is responsible for offloading functions to the Cognit Frontend.

---

## Constructor

```python
DeviceRuntime(config_path: str = DEFAULT_CONFIG_PATH)
```

**Parameters:**
- `config_path` (*str*, optional) – Path to the configuration file used to access the Cognit Frontend.

**Example:**
```python
runtime = DeviceRuntime("/path/to/config.json")
```

---

## Attributes

- **cognit_config** (*CognitConfig*) – Stores Cognit configuration.  
- **sync_result_queue** (*SyncResultQueue*) – Handles synchronous function results.  
- **cognit_logger** (*CognitLogger*) – Logger for runtime messages.  
- **call_queue** (*CallQueue*) – Queue to store Call objects.  
- **current_reqs** (*Scheduling | None*) – Current scheduling requirements.  
- **sm_handler** (*StateMachineHandler | None*) – State machine handler instance.  
- **sm_thread** (*Thread | None*) – Thread running the state machine.

---

## Methods

### `init(init_reqs: dict) -> bool`

Launches the state machine (SM) thread with the provided requirements.  

**Parameters:**
- `init_reqs` (*Scheduling*) – Requirements to be considered when offloading functions.

**Returns:** *bool* – `True` if initialized successfully, `False` otherwise.

**Example:**
```python
runtime.init({"FLAVOUR": "flavour1", "GEOLOCATION": {"latitude": 0.0, "longitude": 0.0}})
```

---

### `stop() -> bool`

Stops the state machine (SM) thread.  

**Returns:** *bool* – `True` if stopped successfully, `False` otherwise.

**Example:**
```python
runtime.stop()
```

---

### `update_requirements(new_reqs: dict) -> bool`

Relaunches the SM thread with new requirements.  

**Parameters:**
- `new_reqs` (*Scheduling*) – New scheduling requirements.

**Returns:** *bool* – `True` if requirements were updated successfully, `False` otherwise.

**Example:**
```python
runtime.update_requirements({"FLAVOUR": "flavour1", "GEOLOCATION": {"latitude": 0.0, "longitude": 0.0}})
```

---

### `call_async(function: Callable, callback: Callable, *params: tuple) -> bool`

Offloads a function asynchronously.  

**Parameters:**
- `function` (*Callable*) – The target function to be offloaded.  
- `callback` (*Callable*) – Callback executed when the offloaded function finishes.  
- `params` (*tuple*) – Arguments for the function.  

**Returns:** *bool* – `True` if the function was queued successfully, `False` otherwise.

**Example:**
```python
def my_callback(result):
    print("Async result:", result)

runtime.call_async(my_function, my_callback, 1, 2, 3)
```

---

### `call(function: Callable, *params: tuple) -> ExecResponse`

Offloads a function synchronously.  

**Parameters:**
- `function` (*Callable*) – The target function to be offloaded.  
- `params` (*tuple*) – Arguments for the function.  

**Returns:** *ExecResponse* – Execution result (or `None` if the call failed).  

**Example:**
```python
result = runtime.call(my_function, "a", "b")
print(result)
```

---

## Full usage example

```python
runtime = DeviceRuntime("/path/to/config.json")

# Initialize with requirements
runtime.init({"FLAVOUR": "flavour0", "GEOLOCATION": {"latitude": 100.0, "longitude": 100.0}})

# Synchronous call
result = runtime.call(my_function, 10, 20)
print(f"Result: {result}")

# Asynchronous call
runtime.call_async(my_function, lambda r: print("Async:", r), 5)

# Update requirements
runtime.update_requirements({"FLAVOUR": "flavour1", "GEOLOCATION": {"latitude": 0.0, "longitude": 0.0}})

# Stop runtime
runtime.stop()
```

# Class: EdgeClusterFrontendClient

Class to interact with the **Edge Cluster Frontend**.  
Handles function execution (sync/async), sending device metrics, and connection status management.

---

## Summary

### Attributes
- `logger` (*CognitLogger*) – Logger instance for client operations.  
- `token` (*str*) – Token used for communication with the Edge Cluster Frontend.  
- `address` (*str*) – URL of the Edge Cluster Frontend.  
- `parser` (*FaasParser*) – Used for serializing and deserializing function parameters.  
- `_has_connection` (*bool*) – Connection status flag.  

### Methods
- [`__init__(token: str, address: str)`](#constructor)  
- [`execute_function(func_id: str, app_req_id: int, exec_mode: ExecutionMode, callback: callable, params_tuple: tuple, timeout: int = 120) -> None | ExecResponse`](#execute_function)  
- [`evaluate_response(response: ExecResponse)`](#evaluate_response)  
- [`get_header(token: str) -> dict`](#get_header)  
- [`get_qparams(app_req_id: int, exec_mode: ExecutionMode) -> dict`](#get_qparams)  
- [`get_serialized_params(params_tuple: tuple) -> list`](#get_serialized_params)  
- [`get_has_connection() -> bool`](#get_has_connection)  
- [`set_has_connection(is_connected: bool)`](#set_has_connection)  

---

## Constructor

```python
EdgeClusterFrontendClient(token: str, address: str)
```

**Parameters:**
- `token` (*str*) – Token for authentication with the Edge Cluster Frontend.  
- `address` (*str*) – Address/URL of the Edge Cluster Frontend.  

**Example:**
```python
client = EdgeClusterFrontendClient(token="mytoken", address="https://edge-cluster.local")
```

---

## Methods

### `execute_function(func_id: str, app_req_id: int, exec_mode: ExecutionMode, callback: callable, params_tuple: tuple, timeout: int = 120) -> None | ExecResponse`

Triggers the execution of a function on the Edge Cluster Frontend.  

**Parameters:**
- `func_id` (*str*) – Identifier of the function to execute.  
- `app_req_id` (*int*) – Identifier of the associated requirements.  
- `exec_mode` (*ExecutionMode*) – Execution mode (`SYNC` or `ASYNC`).  
- `callback` (*callable*) – Function to call after execution (for async mode).  
- `params_tuple` (*tuple*) – Arguments for the function.  
- `timeout` (*int*, optional) – HTTP request timeout in seconds (default: 120).  

**Returns:** *ExecResponse | None* – Returns a result for sync execution, `None` for async.  

**Example:**
```python
result = client.execute_function("func123", 1, ExecutionMode.SYNC, None, (10, 20))
```

### `evaluate_response(response: ExecResponse)`

Evaluates an execution response and updates connection status.  

**Parameters:**
- `response` (*ExecResponse*) – Response object to evaluate.  

**Example:**
```python
client.evaluate_response(exec_response)
```

---

### `get_header(token: str) -> dict`

Generates HTTP headers for requests.  

**Parameters:**
- `token` (*str*) – Authentication token.  

**Returns:** *dict* – Header dictionary.  

**Example:**
```python
header = client.get_header("mytoken")
```

---

### `get_qparams(app_req_id: int, exec_mode: ExecutionMode) -> dict`

Generates query parameters for requests.  

**Parameters:**
- `app_req_id` (*int*) – Requirements identifier.  
- `exec_mode` (*ExecutionMode*) – Execution mode (`SYNC` or `ASYNC`).  

**Returns:** *dict* – Query parameter dictionary.  

**Example:**
```python
params = client.get_qparams(1, ExecutionMode.SYNC)
```

---

### `get_serialized_params(params_tuple: tuple) -> list`

Serializes function arguments for HTTP requests.  

**Parameters:**
- `params_tuple` (*tuple*) – Function arguments.  

**Returns:** *list* – Serialized parameters.  

**Example:**
```python
serialized = client.get_serialized_params((1, "test"))
```

---

### `get_has_connection() -> bool`

Gets the connection status of the client.  

**Returns:** *bool* – `True` if connected, `False` otherwise.  

**Example:**
```python
if client.get_has_connection():
    print("Connected")
```

---

### `set_has_connection(is_connected: bool)`

Sets the connection status of the client.  

**Parameters:**
- `is_connected` (*bool*) – New connection status.  

**Example:**
```python
client.set_has_connection(True)
```

---

## Full usage example

```python
client = EdgeClusterFrontendClient(token="mytoken", address="https://edge-cluster.local")

# Synchronous function execution
result = client.execute_function("func123", 1, ExecutionMode.SYNC, None, (10, 20))
print(result)

# Asynchronous function execution
client.execute_function("func123", 1, ExecutionMode.ASYNC, lambda r: print("Async result:", r), (10, 20))

# Check connection
if client.get_has_connection():
    print("Client connected")
```

# Class: CognitFrontendClient

Class to interact with the **Cognit Frontend Engine**.  
Used to manage application requirements, upload functions to the DaaS Gateway, and retrieve Edge Cluster Frontend addresses.

---

## Summary

### Attributes
- `config` (*CognitConfig*) – Cognit configuration with valid credentials.  
- `endpoint` (*str*) – URL of the Cognit Frontend Engine.  
- `latency_calculator` (*LatencyCalculator*) – Calculates latencies for Edge Cluster Frontends.  
- `is_max_latency_activated` (*bool*) – Flag to indicate if max latency enforcement is enabled.  
- `logger` (*CognitLogger*) – Logger for client operations.  
- `_has_connection` (*bool*) – Connection status flag.  
- `parser` (*FaasParser*) – Used to serialize/deserialize functions.  
- `app_req_id` (*int | None*) – Application requirements ID.  
- `token` (*str | None*) – JWT token for authentication.  
- `offloaded_funs_hash_map` (*dict*) – Stores uploaded function hashes and their DaaS IDs.  
- `available_ecfs` (*list[str]*) – List of available Edge Cluster Frontend addresses.  

### Methods
- [`__init__(config: CognitConfig)`](#constructor)  
- [`init(reqs: Scheduling) -> bool`](#init)  
- [`get_edge_cluster_frontends_available() -> list[str]`](#get_edge_cluster_frontends_available)  
- [`_get_edge_cluster_address() -> str`](#_get_edge_cluster_address)  
- [`_authenticate() -> str`](#_authenticate)  
- [`_app_req_read() -> Scheduling | None`](#_app_req_read)  
- [`_app_req_delete() -> bool`](#_app_req_delete)  
- [`upload_function_to_daas(function: Callable) -> int`](#upload_function_to_daas)  
- [`send_funtion_to_daas(data: UploadFunctionDaaS) -> int`](#send_funtion_to_daas)  
- [`_send_latency_measurements(latencies: str) -> bool`](#_send_latency_measurements)  
- [`_inspect_response(response: req.Response, requestFun: str = "")`](#_inspect_response)  
- [`is_function_uploaded(func_hash: str) -> bool`](#is_function_uploaded)  
- [`get_header(token: str) -> dict`](#get_header)  
- [`get_has_connection() -> bool`](#get_has_connection)  
- [`set_has_connection(new_value: bool)`](#set_has_connection)  
- [`set_token(token)`](#set_token)  
- [`get_app_requirements_id() -> int`](#get_app_requirements_id)  

---

## Constructor

```python
CognitFrontendClient(config: CognitConfig)
```

**Parameters:**
- `config` (*CognitConfig*) – Cognit configuration containing valid user credentials.  

**Example:**
```python
client = CognitFrontendClient(config=my_config)
```

---

## Methods

### `init(reqs: Scheduling) -> bool`

Authenticates and creates/updates application requirements in the Cognit Frontend Engine.  

**Parameters:**
- `reqs` (*Scheduling*) – Requirements of the application.  

**Returns:** *bool* – `True` if initialization was successful (HTTP 200), `False` otherwise.  

**Example:**
```python
success = client.init(app_requirements)
```

---

### `get_edge_cluster_frontends_available() -> list[str]`

Retrieves the addresses of available Edge Cluster Frontend Engines for the current app requirements.  

**Returns:** *list[str]* – List of available Edge Cluster Frontend addresses.  

**Example:**
```python
ecfs = client.get_edge_cluster_frontends_available()
```

---

### `_get_edge_cluster_address() -> str`

Gets the address of the Edge Cluster Frontend Engine with the lowest latency, or the first one if max latency is not activated.  

**Returns:** *str* – Address of the selected Edge Cluster Frontend Engine.  

**Example:**
```python
ecfe = client._get_edge_cluster_address()
```

---

### `_authenticate() -> str`

Authenticates against the Cognit Frontend Engine and retrieves a JWT token.  

**Returns:** *str* – JWT token if authentication succeeds, `None` otherwise.  

**Example:**
```python
token = client._authenticate()
```

---

### `_app_req_read() -> Scheduling | None`

Reads the application requirements using the current `app_req_id`.  

**Returns:** *Scheduling | None* – App requirements or `None` if an error occurred.  

**Example:**
```python
reqs = client._app_req_read()
```

---

### `_app_req_delete() -> bool`

Deletes the application requirements from the Cognit Frontend Engine.  

**Returns:** *bool* – `True` if deletion succeeded (HTTP 204), `False` otherwise.  

**Example:**
```python
success = client._app_req_delete()
```

---

### `upload_function_to_daas(function: Callable) -> int`

Serializes a Python function and uploads it to the DaaS Gateway.  

**Parameters:**
- `function` (*Callable*) – Function to upload.  

**Returns:** *int* – DaaS function ID if successful, `None` otherwise.  

**Example:**
```python
func_id = client.upload_function_to_daas(my_function)
```

---

### `send_funtion_to_daas(data: UploadFunctionDaaS) -> int`

Uploads a `UploadFunctionDaaS` object to the DaaS Gateway.  

**Parameters:**
- `data` (*UploadFunctionDaaS*) – Function data to upload.  

**Returns:** *int* – Function ID if successful, `None` otherwise.  

**Example:**
```python
func_id = client.send_funtion_to_daas(function_data)
```

---

### `_send_latency_measurements(latencies: str) -> bool`

Sends latency measurements to the Cognit Frontend Engine.  

**Parameters:**
- `latencies` (*str*) – JSON string of latencies.  

**Returns:** *bool* – `True` if request succeeded, `False` otherwise.  

**Example:**
```python
success = client._send_latency_measurements(latency_json)
```

---

### `_inspect_response(response: req.Response, requestFun: str = "")`

Logs the response of an HTTP request for debugging purposes.  

**Parameters:**
- `response` (*req.Response*) – Response object.  
- `requestFun` (*str*, optional) – Name of the request.  

**Example:**
```python
client._inspect_response(response, "init_request")
```

---

### `is_function_uploaded(func_hash: str) -> bool`

Checks whether a function has already been uploaded to DaaS.  

**Parameters:**
- `func_hash` (*str*) – Hash of the function code.  

**Returns:** *bool* – `True` if uploaded, `False` otherwise.  

**Example:**
```python
uploaded = client.is_function_uploaded(my_func_hash)
```

---

### `get_header(token: str) -> dict`

Returns the HTTP header for requests.  

**Parameters:**
- `token` (*str*) – Authentication token.  

**Returns:** *dict* – HTTP header.  

**Example:**
```python
header = client.get_header(token)
```

---

### `get_has_connection() -> bool`

Gets the current connection status.  

**Returns:** *bool* – `True` if connected, `False` otherwise.  

**Example:**
```python
status = client.get_has_connection()
```

---

### `set_has_connection(new_value: bool)`

Sets the connection status.  

**Parameters:**
- `new_value` (*bool*) – New connection status.  

**Example:**
```python
client.set_has_connection(True)
```

---

### `set_token(token)`

Sets the JWT token for the client.  

**Parameters:**
- `token` – JWT token.  

**Example:**
```python
client.set_token(my_token)
```

---

### `get_app_requirements_id() -> int`

Returns the current application requirements ID.  

**Returns:** *int* – `app_req_id`.  

**Example:**
```python
app_id = client.get_app_requirements_id()
```

---

## Full usage example

```python
client = CognitFrontendClient(config=my_config)

# Initialize app requirements
success = client.init(app_reqs)

# Get available Edge Cluster Frontends
ecfs = client.get_edge_cluster_frontends_available()

# Upload a Python function to DaaS
func_id = client.upload_function_to_daas(my_function)

# Get connection status
connected = client.get_has_connection()

# Delete app requirements
deleted = client._app_req_delete()
```

# Class: CallQueue

Class to manage the **FIFO queue** of functions to be executed.  
It ensures thread-safe access to the queue with a mutex and supports size limits.

---

## Summary

### Attributes
- `queue` (*list[Call]*) – Internal FIFO list of calls.  
- `mutex` (*Lock*) – Mutex to ensure thread-safe access.  
- `size_limit` (*int*) – Maximum number of calls allowed in the queue.  
- `cognit_logger` (*CognitLogger*) – Logger instance for queue operations.  

### Methods
- [`__init__(size_limit: int = 50)`](#constructor)  
- [`add_call(call: Call) -> bool`](#add_callcall-call---bool)  
- [`get_call() -> Call | None`](#get_call---call--none)  
- [`__len__() -> int`](#__len__---int)  

---

## Constructor

```python
CallQueue(size_limit: int = 50)
```

**Parameters:**
- `size_limit` (*int*, optional) – Maximum number of calls allowed in the queue (default: `50`).

**Example:**
```python
queue = CallQueue(size_limit=100)
```

---

## Methods

### `add_call(call: Call) -> bool`

Adds a call to the end of the queue.  

**Parameters:**
- `call` (*Call*) – The function call to enqueue.  

**Returns:** *bool* – `True` if the call was successfully added, `False` if the queue is full.  

**Example:**
```python
call = Call(function=my_function, fc_lang="PY", mode="ASYNC", callback=None, params=(1, 2))
queue.add_call(call)
```

---

### `get_call() -> Call | None`

Retrieves and removes the first call in the queue.  

**Returns:** *Call | None* – The next call in the queue, or `None` if the queue is empty.  

**Example:**
```python
next_call = queue.get_call()
if next_call:
    print("Got a call:", next_call)
```

---

### `__len__() -> int`

Returns the number of calls currently in the queue.  

**Returns:** *int* – Current queue length.  

**Example:**
```python
print("Queue length:", len(queue))
```

---

## Full usage example

```python
queue = CallQueue(size_limit=3)

# Add calls
queue.add_call(Call(function=my_function, fc_lang="PY", mode="SYNC", callback=None, params=(10,)))
queue.add_call(Call(function=my_function, fc_lang="PY", mode="ASYNC", callback=None, params=(20,)))

# Get calls
first = queue.get_call()
print("Dequeued:", first)

# Check length
print("Remaining in queue:", len(queue))
```

# Class: SyncResultQueue

Class to manage a **thread-safe queue** for synchronous execution results.  
Uses a mutex and condition variable to safely handle a single result at a time.

---

## Summary

### Attributes
- `result` (*ExecResponse | None*) – Stores the current result in the queue.  
- `mutex` (*Lock*) – Mutex to ensure thread-safe access.  
- `condition` (*Condition*) – Condition variable used to wait for and notify availability of results.  
- `cognit_logger` (*CognitLogger*) – Logger instance for queue operations.  

### Methods
- [`__init__()`](#constructor)  
- [`add_sync_result(result: ExecResponse) -> bool`](#add_sync_resultresult-execresponse---bool)  
- [`get_sync_result() -> ExecResponse`](#get_sync_result---execresponse)  

---

## Constructor

```python
SyncResultQueue()
```

**Example:**
```python
sync_queue = SyncResultQueue()
```

---

## Methods

### `add_sync_result(result: ExecResponse) -> bool`

Adds a result to the queue. If the queue already contains a result, it will be discarded.  

**Parameters:**
- `result` (*ExecResponse*) – Result to be added to the queue.  

**Returns:** *bool* – `True` if the result was added successfully, `False` if the queue was full.  

**Example:**
```python
sync_queue.add_sync_result(exec_response)
```

---

### `get_sync_result() -> ExecResponse`

Retrieves and removes the result from the queue.  
If no result is available, the method will wait until one is added.  

**Returns:** *ExecResponse* – The result from the queue.  

**Example:**
```python
result = sync_queue.get_sync_result()
print("Received result:", result)
```

---

## Full usage example

```python
sync_queue = SyncResultQueue()

# Producer: add a result
sync_queue.add_sync_result(exec_response)

# Consumer: get the result (will wait if no result is available)
result = sync_queue.get_sync_result()
print("Result received:", result)
```

# Class: LatencyCalculator

Class to calculate network latency to edge clusters using simple ping commands.

---

## Summary

### Attributes
- `logger` (*CognitLogger*) – Logger instance for latency calculation operations.  

### Methods
- [`__init__()`](#constructor)  
- [`get_simple_cmd_output(cmd, stderr=STDOUT) -> str`](#get_simple_cmd_outputcmd-stderrstdout---str)  
- [`get_latency_for_clusters(edge_clusters: list) -> dict`](#get_latency_for_clustersedge_clusters-list---dict)  
- [`calculate(ip: str) -> float`](#calculateip-str---float)  

---

## Constructor

```python
LatencyCalculator()
```

**Example:**
```python
lat_calc = LatencyCalculator()
```

---

## Methods

### `get_simple_cmd_output(cmd, stderr=STDOUT) -> str`

Executes a simple external command and returns its output.  

**Parameters:**
- `cmd` (*str*) – Command to execute.  
- `stderr` (*optional*, default: `STDOUT`) – Where to redirect standard error.  

**Returns:** *str* – Command output.  

**Raises:** *OSError* if the command fails to execute.  

**Example:**
```python
output = lat_calc.get_simple_cmd_output("ping -c 1 8.8.8.8")
```

---

### `get_latency_for_clusters(edge_clusters: list) -> dict`

Calculates the latency for a list of edge clusters.  

**Parameters:**
- `edge_clusters` (*list[str]*) – List of edge cluster IPs or URLs.  

**Returns:** *dict* – Mapping of cluster address to latency in milliseconds. Returns an error dictionary if no valid clusters are found.  

**Example:**
```python
latencies = lat_calc.get_latency_for_clusters(["https://cluster1.local", "http://cluster2.local"])
```

---

### `calculate(ip: str) -> float`

Calculates the latency to a given IP address.  

**Parameters:**
- `ip` (*str*) – IP address to calculate latency for.  

**Returns:** *float* – Latency in milliseconds, or `-1.0` if parsing fails.  

**Example:**
```python
latency = lat_calc.calculate("8.8.8.8")
```

---

## Full usage example

```python
lat_calc = LatencyCalculator()

# Calculate latency for a single IP
latency = lat_calc.calculate("8.8.8.8")
print(f"Latency: {latency} ms")

# Calculate latency for multiple edge clusters
edge_clusters = ["https://cluster1.local", "http://cluster2.local"]
latencies = lat_calc.get_latency_for_clusters(edge_clusters)
print("Latencies:", latencies)
```

# Class: FaasParser

Class responsible for **serializing Python functions** for offloading and **deserializing results** returned from a serverless runtime.

---

## Summary

### Methods
- [`__init__()`](#constructor)  
- [`serialize(fc) -> str`](#serializefc---str)  
- [`deserialize(input: str) -> Any`](#deserializeinput-str---any)  

---

## Constructor

```python
FaasParser()
```

**Example:**
```python
parser = FaasParser()
```

---

## Methods

### `serialize(fc) -> str`

Serializes a Python function for offloading. Clears the `__globals__` attribute temporarily to avoid sending the global namespace. The function is then **cloudpickled** and **base64 encoded**.

**Parameters:**
- `fc` (*Callable*) – Python function to serialize.  

**Returns:** *str* – Base64-encoded serialized function.  

**Example:**
```python
serialized_func = parser.serialize(my_function)
```

---

### `deserialize(input: str) -> Any`

Deserializes a function or result returned from a serverless runtime. The input should be a **base64-encoded cloudpickled string**.

**Parameters:**
- `input` (*str*) – Base64-encoded serialized function/result.  

**Returns:** *Any* – Deserialized Python object (function, data, etc.).  

**Example:**
```python
result = parser.deserialize(serialized_result)
```

---

## Full usage example

```python
parser = FaasParser()

# Serialize a function
def add(a, b):
    return a + b

serialized = parser.serialize(add)

# Deserialize it back
deserialized_add = parser.deserialize(serialized)
print(deserialized_add(2, 3))  # Output: 5
```

# Class: CognitConfig

Class to manage and load **Cognit configuration** from a YAML file.  
Handles credentials, API endpoints, and other runtime configuration parameters.

---

## Summary

### Attributes
- `cf` (*dict*) – Parsed YAML configuration.  
- `_cognit_frontend_engine_endpoint` (*str | None*) – Cached Cognit Frontend Engine endpoint.  
- `_cognit_frontend_engine_port` (*int | None*) – Cached Cognit Frontend Engine port.  
- `_cognit_frontend_engine_usr` (*str | None*) – Cached username for Cognit Frontend Engine.  
- `_cognit_frontend_engine_pwd` (*str | None*) – Cached password for Cognit Frontend Engine.  
- `_servl_runt_port` (*int | None*) – Cached serverless runtime port (optional).  

### Methods / Properties
- [`__init__(config_path=DEFAULT_CONFIG_PATH)`](#constructor)  
- [`get_prov_context() -> tuple`](#get_prov_context---tuple)  
- [`cognit_frontend_engine_endpoint`](#cognit_frontend_engine_endpoint)  
- [`cognit_frontend_engine_port`](#cognit_frontend_engine_port)  
- [`cognit_frontend_engine_cfe_usr`](#cognit_frontend_engine_cfe_usr)  
- [`cognit_frontend_engine_cfe_pwd`](#cognit_frontend_engine_cfe_pwd)  
- [`servl_runt_port`](#servl_runt_port)  

---

## Constructor

```python
CognitConfig(config_path=DEFAULT_CONFIG_PATH)
```

**Parameters:**
- `config_path` (*str*, optional) – Path to the YAML configuration file. Defaults to `"./examples/cognit-template.yml"`.  

**Example:**
```python
config = CognitConfig(config_path="./my_config.yml")
```

---

## Methods / Properties

### `get_prov_context() -> tuple`

Returns a tuple with provision context from the configuration.

**Returns:** *tuple* – `(host, port, pe_usr)` from the default configuration.  

**Example:**
```python
host, port, user = config.get_prov_context()
```

---

### `cognit_frontend_engine_endpoint`

**Property** – Returns the Cognit Frontend Engine endpoint.  
Lazy-loaded from the YAML configuration.

**Example:**
```python
endpoint = config.cognit_frontend_engine_endpoint
```

---

### `cognit_frontend_engine_port`

**Property** – Returns the Cognit Frontend Engine port.  
Lazy-loaded from the YAML configuration.

**Example:**
```python
port = config.cognit_frontend_engine_port
```

---

### `cognit_frontend_engine_cfe_usr`

**Property** – Returns the Cognit Frontend Engine username.  

**Example:**
```python
user = config.cognit_frontend_engine_cfe_usr
```

---

### `cognit_frontend_engine_cfe_pwd`

**Property** – Returns the Cognit Frontend Engine password.  

**Example:**
```python
password = config.cognit_frontend_engine_cfe_pwd
```

---

### `servl_runt_port`

**Property** – Returns the serverless runtime port (optional, may be removed in the future).  

**Example:**
```python
port = config.servl_runt_port
```

---

## Full usage example

```python
config = CognitConfig(config_path="./examples/cognit-template.yml")

# Access endpoint and credentials
endpoint = config.cognit_frontend_engine_endpoint
port = config.cognit_frontend_engine_port
user = config.cognit_frontend_engine_cfe_usr
pwd = config.cognit_frontend_engine_cfe_pwd

# Get provision context
host, port, pe_usr = config.get_prov_context()
```


