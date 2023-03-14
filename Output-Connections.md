# ## Versions starting with 2.0 and above
Due to features planned for the future, the pin assignment must unfortunately be changed. 

However, this has the advantage that with the new assignment in almost no case a transistor is still needed.

**For connection diagrams BEFORE v2.0 see [here](https://github.com/softwarecrash/DALY-BMS-to-MQTT/wiki/Output-Connections#-versions-before-2x)**
## Direct connection to the BMS
### WEMOS D1 Mini
![DALY BMS Pinout MQTT-Projekt V2 BMS](https://user-images.githubusercontent.com/17761850/220006320-2df969cb-0669-4a2d-902f-d1b3883581a4.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D8 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

### ESP-01
![DALY BMS Pinout MQTT-Projekt V2 BMS ESP-01](https://user-images.githubusercontent.com/17761850/220001325-c944ec4a-95ec-4fee-b814-c21b071014e8.png)

**We assume no warranty and / or recourse for destroyed devices.**

## Connection via USB cable from BT dongle
### WEMOS D1 Mini
![DALY BMS Pinout MQTT-Projekt V2 USB](https://user-images.githubusercontent.com/17761850/224975832-7d1b798d-4a87-4635-9a8b-7fc8a8e1cd65.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D8 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

### ESP-01
![DALY BMS Pinout MQTT-Projekt V2 USB-ESP-01](https://user-images.githubusercontent.com/17761850/223388134-25554f9c-f430-422d-bfbe-1ebe21afc6ce.png)

**We assume no warranty and / or recourse for destroyed devices.**
***
***
# ## Versions BEFORE 2.x
## Direct connection to the BMS
### Standard version
![DALY BMS Pinout MQTT-Projekt BC327](https://user-images.githubusercontent.com/17761850/215204367-cbaa7d38-b677-4b70-877a-6d207ccfa304.png)
### Galvanically isolated version
![DALY BMS Pinout MQTT-Projekt ADUM1201](https://user-images.githubusercontent.com/17761850/215204427-e950bc73-a3c5-41ef-8f42-07ae07e8e7a4.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

## Connection via USB cable from BT dongle
### Standard version
![DALY BMS Pinout MQTT-Projekt USB-BC327](https://user-images.githubusercontent.com/17761850/223388258-125dd43d-f98f-459a-809a-f5fabbe49c34.png)
### Galvanically isolated version
![DALY BMS Pinout MQTT-Projekt USB-ADUM1201](https://user-images.githubusercontent.com/17761850/223388318-97e7aa73-fb26-42ed-bace-5bcb1cc6fab1.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D6 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!
