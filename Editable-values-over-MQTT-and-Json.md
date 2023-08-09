for manipulating the BMS use the following DataPoints

# Device Settings
| MQTT Topic | Description | Value |
|--------------------------|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

`<topic>/Device_Control/Pack_SOC` you can set the SOC for calibration, the value is float 0.0-100.0

`<topic>/Device_Control/Pack_DischargeFET` switch the Discharge FET, the value is true | false

`<topic>/Device_Control/Pack_ChargeFET` switch the Charge FET, the value is true | false

`<topic>/Device_Control/Wake_BMS` Wake the BMS remote, the Value is true

you can also control the relais on GPIO14 using MQTT if its set to Manual / MQTT Mode in the Settings

`<topic>/Device_Control/Relais` switch the relais, the value is true | false