# ## Versions starting with 2.0 and above
Due to features planned for the future, the pin assignment must unfortunately be changed. 

However, this has the advantage that with the new assignment in almost no case a transistor is still needed.
![coming soon](https://user-images.githubusercontent.com/17761850/219753244-bfc4ac8f-fee3-458b-b436-9259e6560133.png)
**For connection diagrams BEFORE v2.0 see [here](https://github.com/softwarecrash/DALY-BMS-to-MQTT/wiki/Output-Connections#-versions-before-2x)**
## Direct connection to the BMS
### WEMOS D1 Mini
![DALY BMS Pinout MQTT-Projekt V2 BMS](https://user-images.githubusercontent.com/17761850/219742647-a18b9523-479f-4ce9-87d7-ce3122342fec.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

### ESP-01
![DALY BMS Pinout MQTT-Projekt V2 BMS ESP-01](https://user-images.githubusercontent.com/17761850/219744452-0ad7450b-616d-499e-a3c0-e895b73d9805.png)

**We assume no warranty and / or recourse for destroyed devices.**

## Connection via USB cable from BT dongle
### WEMOS D1 Mini
![DALY BMS Pinout MQTT-Projekt V2 USB](https://user-images.githubusercontent.com/17761850/219742978-f15d3156-5246-4d98-bedb-ae4c50b60ed9.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

### ESP-01
![DALY BMS Pinout MQTT-Projekt V2 USB-ESP-01](https://user-images.githubusercontent.com/17761850/219744888-5f61d580-47a3-47b5-a5c0-21bda38a894c.png)

**We assume no warranty and / or recourse for destroyed devices.**

# ## Versions BEFORE 2.x
## Direct connection to the BMS
#### Standard version
![DALY BMS Pinout MQTT-Projekt BC327](https://user-images.githubusercontent.com/17761850/215204367-cbaa7d38-b677-4b70-877a-6d207ccfa304.png)
#### Galvanically isolated version
![DALY BMS Pinout MQTT-Projekt ADUM1201](https://user-images.githubusercontent.com/17761850/215204427-e950bc73-a3c5-41ef-8f42-07ae07e8e7a4.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

## Connection via USB cable from BT dongle
#### Standard version
![DALY BMS Pinout MQTT-Projekt USB-BC327](https://user-images.githubusercontent.com/17761850/215232378-96f70f17-87ef-4e0c-b7ed-9302562fc572.png)
#### Galvanically isolated version
![DALY BMS Pinout MQTT-Projekt USB-ADUM1201](https://user-images.githubusercontent.com/17761850/215232403-2cb4277d-52ed-490f-84cf-a55634892daf.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

#### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!
