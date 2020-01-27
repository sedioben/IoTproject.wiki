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

**Hier muss das ganze noch in Fließtext eingefügt werden. Hier ein Beispiel von einer anderen Gruppe:! **

According to Fleisch's architecture model, the physical thing is the table, the sensors and actuators are our NFC readers, name tags and seating plan, the connectivity is the NFC, USB and ethernet link between the devices. Analytics is not yet covered by our prototype other then the simple processing of the NFC reader information and distributing that information to the seating plan, name tags and triggering the email summary which represent our digital services.

When looking at the physical layers of communication between the individual components of 9to5connect, the choice for the method of the table reading information from the badge was between WIFI, Bluetooth and NFC. For our use case we only need those two components to communicate within a few centimeters and the badges only work as passive communicators, therefore we selected Near Field Communication for our prototype. The NFC reader of the table, and the LED nametags are both communicating with the Raspberry Pi via USB.

The application will then use IP and TCP for the communication with the company contacts database and email server which is then accessible for the users via HTTPS