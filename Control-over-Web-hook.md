**Switch discharge fet on**

`http://DEVICE_IP/set?dischargefet=1`

**Switch discharge fet off**

`http://DEVICE_IP/set?dischargefet=0`

**Switch charge fet on**

`http://DEVICE_IP/set?chargefet=1`

**Switch charge fet off**

`http://DEVICE_IP/set?chargefet=0`

**Set SOC to (e.g.) 50%**

`http://DEVICE_IP/set?soc=50`

**Switch output relais on**

`http://DEVICE_IP/set?relais=1`

**Switch output relais off**

`http://DEVICE_IP/set?relais=0`

**Reboot BMS**

`http://DEVICE_IP/set?bmsreset=true`

**Wake BMS**

`http://DEVICE_IP/set?bmswake=true`

for using the api over http/php use this fix
https://github.com/softwarecrash/DALY-BMS-to-MQTT/issues/83