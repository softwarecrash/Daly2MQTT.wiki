for manipulating the BMS use the following DataPoints
for iobroker and ohter the data for this point will send once at start up to create paths in mqtt broker

`/Device_Control/Pack_SOC` you can set the SOC for calibration, the value is int 0-100

`/Device_Control/Pack_DischargeFET` switch the Discharge FET, the value is true | false

`/Device_Control/Pack_ChargeFET` switch the Charge FET, the value is true | false

for the json variant, just manupulate the json string and send it back