## Sign up for service
For being able to collect your device's geolocation coordinates based on the IP address, the [ipinfo.io](https://ipinfo.io/) can be used.
One needs to sing up to obtain a token for querying certain restricted functionalities of the RESTful API.
After the user has signed up and has a token, the following script shows how to collect geolocation information, that could be used in a given example:

## Use restricted and not restricted endpoints, for getting device's public IP address, and for getting geolocation information based on it:
```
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