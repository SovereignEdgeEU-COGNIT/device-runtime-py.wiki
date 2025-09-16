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
runtime.init({"cpu": 2, "memory": "1GB"})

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



