## **Overview**
![](https://github.com/sedioben/IoTproject/blob/master/Communication%20Behavior.png)
## **Gateway`ing**

TEXT and Picture


## **Messaging**

TEXT


<br>

## Data Transport

TEXT

When looking at the physical layers of communication between the individual components of 9to5connect, the choice for the method of the table reading information from the badge was between WIFI, Bluetooth and NFC. For our use case we only need those two components to communicate within a few centimeters and the badges only work as passive communicators, therefore we selected Near Field Communication for our prototype. The NFC reader of the table, and the LED nametags are both communicating with the Raspberry Pi via USB.

The application will then use IP and TCP for the communication with the company contacts database and email server which is then accessible for the users via HTTPS