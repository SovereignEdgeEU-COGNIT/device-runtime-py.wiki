# App Requirements description

To enable the user application to define application requirements, also known as functional requirements, it should allow the user to specify preferences for the orchestration of resources where the function will be offloaded. This will empower users to customize and optimize the resource allocation based on their specific needs.

These requirements should match with the data model define in the following file:
[data model](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/feature/edge-cluster-selection/cognit/models/_cognit_frontend_client.py#L9)

The meaning of the available requirements is the following:

* **FLAVOUR**: It is a string that describes the flavour of the runtime. It is mandatory to set this requirement as it is used to define in which type of serverless runtime will the functions be executed in terms of dependencies and computing resources.
* **MAX_LATENCY**: It defines the maximun latency that the user application will tolerate when offloading a function. It is an integer optional parameter that, when it is established, it will select the Edge Cluster with the least latency. Therefore, the COGNIT framework is currently a best effort service.
* **MAX_FUNCTION_EXECUTION_TIME**: It is a float optional requirement that sets the max execution time allowed for the offloaded function.
* **MIN_ENERGY_RENEWABLE_USAGE**: An integer optional requirement that sets the minimum energy renewable percentage to be used when executing the function.
* **GEOLOCATION**: It is a mandatory requirement as it is used to select the nearest Edge Cluster for the user application if the MAX_LATENCY requirement is not set. This parameter is composed of a dictionary with two keys ("latitude" and "longitude") that have to be filled with float values.

The way to set these requirements is demonstrated in this [example](https://github.com/SovereignEdgeEU-COGNIT/device-runtime-py/blob/feature/edge-cluster-selection/examples/minimal_offload_sync.py#L51)

# Offload minIO example

# Geolocation based on IP address service

To obtain a device's geolocation coordinates based on its IP address, you can use [ipinfo.io](https://ipinfo.io/)
. Signing up is required to obtain a token, which allows access to certain restricted features of the RESTful API.

Once the user has registered and obtained a token, the following script demonstrates how to retrieve geolocation information that can be used in a given example:

It uses both restricted and unrestricted endpoints to fetch the device's public IP address and retrieve geolocation information based on it.

```python
import requests

def get():
    endpoint = 'https://ipinfo.io/ip'
    response = requests.get(endpoint, verify = True)

    if response.status_code != 200:
        return 'Status:', response.status_code, 'Problem with the request. Exiting.'
        exit()

    #data = response.json()
    data = response.text.strip()

    #return data['ip']
    return data

token="<your_token_value_here>"
my_addr=get()
endp = "https://ipinfo.io/{0}?token={1}".format(my_addr, token)
#get my ip
r = requests.get(endp, verify = True)

#print my geoloc
print(r.text)
```

Output of the example script that can be parsed to use as COGNIT's geolocation coordinate input:

```
{
  "ip": "XXX.XXX.XXX.XXX",
  "city": "Your city",
  "region": "Basque Country",
  "country": "ES",
  "loc": "XX.xx,YY.yy",
  "org": "XX Autonomous System",
  "postal": "20500",
  "timezone": "Europe/Madrid"
}
```