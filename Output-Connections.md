# Direct connection to the BMS
#### Standard version:
![DALY BMS Pinout MQTT-Projekt BC327](https://user-images.githubusercontent.com/17761850/215204367-cbaa7d38-b677-4b70-877a-6d207ccfa304.png)
#### Galvanically isolated version:
![DALY BMS Pinout MQTT-Projekt ADUM1201](https://user-images.githubusercontent.com/17761850/215204427-e950bc73-a3c5-41ef-8f42-07ae07e8e7a4.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features:
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

# Connection via USB cable from BT dongle
#### Standard version:
![DALY BMS Pinout MQTT-Projekt USB-BC327](https://user-images.githubusercontent.com/17761850/215232378-96f70f17-87ef-4e0c-b7ed-9302562fc572.png)
#### Galvanically isolated version:
![DALY BMS Pinout MQTT-Projekt USB-ADUM1201](https://user-images.githubusercontent.com/17761850/215232403-2cb4277d-52ed-490f-84cf-a55634892daf.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features:
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!
