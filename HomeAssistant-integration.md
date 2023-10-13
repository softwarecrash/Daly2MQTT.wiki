The integration of Daly2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

<a href="http://www.youtube.com/watch?feature=player_embedded&v=44vWgvT_wQc" target="_blank">
 <img src="http://img.youtube.com/vi/44vWgvT_wQc/0.jpg" alt="Watch the video" />
</a>

**2. Daly2MQTT must be installed and configured.**
![273698068-26f63cbd-180f-462d-bcac-364ecc8eaca3](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/b5c2ddb5-cd13-4ea1-94eb-66c2ed79aee4)


**3. There must be data in the WebUI.**

![273698116-4ec92c22-4257-43e9-8e20-807fb53b9786](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/8575f2d3-b2c3-414a-ab8d-caf77b2a969e)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**

![273698164-0d8af572-d1cc-41d6-a594-e7b5b206ce8a](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/41ed35c7-03d9-4c9d-b206-4190841fc295)




**2. Go to the address bar of the browser in WebUI and enter http://WebUI-IP/set?ha**

![273698325-28a3eb8f-7bd0-4cdd-ab2b-a6df941eaf13](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/fc727007-eab4-4cfb-9552-0e8724fa98be)
![273698343-9bbb4835-bbf8-478f-a668-0252e4eaad33](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/68072cfc-4e55-49bc-ab7d-cafb9003321c)





# Display in HomeAssistant


**1. As a device in MQTT list**


![273700547-f1279c9b-e5de-4b1a-a34b-9e52644412ae](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/e29ed548-e6cf-4d40-b9ed-ffb1916d8844)





**2. The device itself**

![273700601-ea4a8afd-cce9-4057-9827-83a954fd8184](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/5fbff2b9-cf4e-4e96-a708-11f7c46057b8)
![273700615-83a72d18-374f-4198-95c1-265e4bc5bc33](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/ee19a54e-6097-457f-a906-323cef01f4fb)




**3. In the dashboard**

![273700655-099ed0c4-936b-43ed-a250-cca0ae1c7c39](https://github.com/softwarecrash/Daly2MQTT/assets/44615614/cecdd126-ec27-40ff-be2a-16b979135dc8)


If there no data in the dashboard, reboot system!!!

thanks to @Jarnsen for the work!!!

