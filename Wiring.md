# Direct connection to the BMS
## WEMOS D1 Mini
![DALY BMS Pinout MQTT-Projekt V2 BMS](https://user-images.githubusercontent.com/17761850/220006320-2df969cb-0669-4a2d-902f-d1b3883581a4.png)

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D8 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

## ESP-01
![DALY BMS Pinout MQTT-Projekt V2 BMS ESP-01](https://user-images.githubusercontent.com/17761850/220001325-c944ec4a-95ec-4fee-b814-c21b071014e8.png)

**We assume no warranty and / or recourse for destroyed devices.**

# Connection via USB cable from BT dongle

## WEMOS D1 Mini
:warning: **WARNING: Daly has launched the new WIFI+BT dongles on the market. These differ completely in the pin assignment from the old BT dongle. Both the pin assignment and the power supply (now 12V instead of the previous 3.3V) are different. If you buy a new BMS that comes with a WIFI+BT dongle, NEVER connect the supplied cable to your circuit board. We are currently working on a solution for this.**

:rotating_light: _This graphic has been removed for security reasons. It is no longer compatible with the new WIFI+BT dongles from Daly and would cause hardware damage._

**If you supply the Wemos externally with power: NEVER use for example 5V output of the battery or similar. ALWAYS use a separate USB power supply (cell phone charger). Otherwise there is a risk that the Wemos will be destroyed!**

**We assume no warranty and / or recourse for destroyed devices.**

### Optional Features
Pin D8 of the Wemos is for the wake. Please connect according to wiring, **NEVER** connect the pin directly to the BMS!

Pin D5 of the Wemos is for the relay. However, this requires a relay with driver module. **NEVER** connect a "naked" relay to the pin!

## ESP-01
:warning: **WARNING: Daly has launched the new WIFI+BT dongles on the market. These differ completely in the pin assignment from the old BT dongle. Both the pin assignment and the power supply (now 12V instead of the previous 3.3V) are different. If you buy a new BMS that comes with a WIFI+BT dongle, NEVER connect the supplied cable to your circuit board. We are currently working on a solution for this.**

:rotating_light: _This graphic has been removed for security reasons. It is no longer compatible with the new WIFI+BT dongles from Daly and would cause hardware damage._

**We assume no warranty and / or recourse for destroyed devices.**

# Warnings and notes

:warning: **A simultaneous connection of the WEMOS/ESP and the BT dongle does NOT work!!! Don't even try it!** :warning:

:rotating_light: **For a given occasion:** :rotating_light:

No matter whether you have a self-made board or one of our boards. Never (**never never!**) supply them either via the BMS **externally** with power supply via the Wemos, nor with several BMS connect several Wemos via the same power supply!
If you connect batteries in parallel, you will build a GND loop. If you connect batteries in series, you short-circuit the batteries (minus of battery 1 is not equal to minus of battery 2, etc.).

# 