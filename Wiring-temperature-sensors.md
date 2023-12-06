**From firmware version 2.10.2, Daly2MQTT also supports the connection of DS18B20 temperature sensors.**

# Wiring

![image](https://github.com/softwarecrash/Daly2MQTT/assets/17761850/d01ef724-7e29-4d0c-973c-2ad88a93d9f6)


# Definition of the sensors

The sensors are sorted by Wemos in ascending order according to their internal serial number.
To ensure that the displayed sensor number one can also be assigned to cell number one, for example, proceed as follows:

- Connect all planned sensors
- warm up the sensors one by one by hand and see which value rises, e.g. in MQTT or /livejson.
- For example, if it is the value of the DS18B20_4, then mark this with a 4.
- Do exactly the same with the next sensor
- Once you have identified all the sensors in this way, you know the correct sequence

If at some time one or more sensors are replaced with new ones, this process must be repeated completely.