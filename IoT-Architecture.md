In the Internet of Things, **digital business model patterns inevitably mix with those from the non-digital world** to form a **hybrid construct**, as is particularly evident from the value creation stages of an abstract Internet of Things application. Elgar Fleisch has developed a **mulit-layer IoT architecture model** based on the following five levels:

* **Level 1: Physical Thing** <br>
Physical part of a solution delivers the first direct and physical benefit to the user.

* **Level 2: Sensor/Actuators** <br>
  Adds a minicomputer with sensors and actuators to the physical thing.

* **Level 3: Connectivity** <br>
  Provides the lower levels, especially sensors and actuators, with access to the Internet and thus global access. 

* **Level 4: Analytics** <br>
  Connectivity per se provides no added value. It collects, stores, plausibilises and classifies sensor data, 
  incorporates findings from other web services and calculates consequences for the actuators.

* **Level 5: Digital Services** <br>
  At this highest level, the possibilities from the lower levels are structured into digital services 
  and packed in a suitable form.
 
![](https://github.com/sedioben/IoTproject/blob/master/IOTArchitecture1.png)


## Come'N'Eat

The following figure visualizes the digital and physical value creation stages of the Internet of Things application based on the model of Fleisch for the Come'N'Eat service: 

![](https://github.com/sedioben/IoTproject/blob/master/IoTArchitecture.png)

According to Fleisch's architecture model, the physical things are the **watch from the customer** and the **lock at the door**. Sensors and actuators are the **NFC tags, the smartwatch and smartphone, the Nuki lock and the Amazon echo dot**. <br>
The corresponding connectivity is realized through **NFC, WiFi, Cellular, Bluetooth and Ethernet**. 
Because sensors and data is not much worth without analytics, we use a **AWS analytics service** to analyze the data and provide insights. <br><br>
Our digital service consists of two main points: 
* Analysis of the customers personal profile and nutrition preferences to create meal suggestions. 
* Ordering the selected meal from the delivery service, planning the delivery and controlling access to the customers home to deliver the meal while the customer is away. 
