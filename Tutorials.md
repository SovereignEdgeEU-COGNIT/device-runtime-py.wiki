# App Requirements description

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