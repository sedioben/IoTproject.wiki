## IoT Stacks (Fleisch)

The following figure visualizes the digital and physical value-creation stages of the Internet of Things application based on the IoT stacks of Fleisch for the Come'N'Eat service: [1]

![](https://github.com/sedioben/IoTproject/blob/master/IoTArchitecture.png)

According to Fleisch's architecture model, the physical things are the **watch from the customer** and the **lock at the door**. Sensors and actuators are the **NFC tags, the smartwatch and smartphone, the Nuki lock and the Amazon echo dot**. 
The corresponding connectivity is realized through **NFC, WiFi, Cellular, Bluetooth and Ethernet**. 
Because sensors and data are not much worth without analytics, we use an **AWS analytics service** to analyze the data and provide insights. <br><br>
Our digital service consists of two main points: 
* Analysis of the customer's personal profile and nutrition preferences to create meal suggestions. 
* Ordering the selected meal from the delivery service, planning the delivery and controlling access to the customers home to deliver the meal while the customer is away. 

An important note is that levels 1 to 5 cannot be created independently. Therefore the **connecting arrows** are drawn **bidirectionally**. A valuable IoT solution is usually not the addition of the levels, but an **integration that extends into the physical level**.

## Network Organisation and Structure

![](https://github.com/sedioben/IoTproject/blob/master/Network_Organization.jpg)

In our IoT set up we have the following network organizations and structures: 
* The Smartphone and the Smartwatch are connected via Bluetooth in a star topology.
* The Smartphone and the Internet are connected through cellular which is also organized in a star topology
* The Internet any our backend service are connected through Wide Area Network / LAN which is also organized in a star topology
* The Internet and the food delivery are connected through Wide Area Network / LAN which is also organized in a star topology
* The food delivery driver with the Internet are connected through cellular which is also organized in a star topology
* Nuki lock with the Nuki bridge are organized in a Bluetooth ad hoc topology
* Nuki bridge with the router are connected through ethernet/wifi which is also organized in a star topology
* Amazon Echo with the router are connected through ethernet which is organized in a star topology
* The router with the Internet are connected through Wide Area Network / LAN which is organized in a star topology

## Operation Mode

The only operation mode which is not 'infrastructure' is the operation mode between the Nuki door lock and the Nuki bridge. 

***

Source: <br>
[1] https://www.iot-lab.ch/wp-content/uploads/2014/09/GM-im-IOT_Bosch-Lab-White-Paper.pdf