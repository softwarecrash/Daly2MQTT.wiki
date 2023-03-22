# Classic MQTT
for manipulating the BMS use the following DataPoints

`/Device_Control/Pack_SOC` you can set the SOC for calibration, the value is float 0.0-100.0

`/Device_Control/Pack_DischargeFET` switch the Discharge FET, the value is true | false

`/Device_Control/Pack_ChargeFET` switch the Charge FET, the value is true | false

for the json variant, just manupulate the json string and send it back

you can also control the relais on GPIO14 using MQTT if its set to Manual / MQTT Mode in the Settings

`/Device_Control/Relais` switch the relais, the value is true | false

# Json Style
for manipulate the BMS in json style mode send the following json to Topic/Device_Control


`{
  "Device": {

    "Relais_Active": <value>,

    "Relais_Manual": <value>

  },

  "Pack": {

    "SOC": <value>,

    "DischargeFET": <value>,

    "ChargeFET": <value>

  }

}`

