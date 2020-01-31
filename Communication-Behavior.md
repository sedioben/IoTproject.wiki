## **Overview**
![](https://github.com/sedioben/IoTproject/blob/master/CommunicationBehaviourFull.png)
## **Gateways**

Not every device in our setup is internet capable. 
**Gateways are necessary for:** 
* The Amazon Echo -> The router is the gateway to the internet. 
* The Nuki lock and the Nuki bridge -> The router is the gateway to the internet.

**Devices are organizing their connection to the internet:**
* Smartphone and Smartwatch are connected through Bluetooth.
* Smartphones and the Internet are connected through cellular.
* Our Servers and the Internet are connected through WAN / LAN.
* The food delivery company and the Internet are connected through WAN / LAN.
* The customer's router and the Internet are connected through WAN / LAN.
* The deliverer's smartphone and the Internet are connected through cellular.
* The deliverer's smartphone and the NFC tag are connected through NFC.
* Nuki lock and the smartphone are connected through Bluetooth.
* Nuki lock and the Nuki bridge are connected through Bluetooth (Ad hoc).
* Amazon Echo and the router are connected through WLAN/LAN. 

## **Messaging**

When it comes to messaging, we often have both in our set up - push and pull. 

**Overview of all the push connections:**
* The Smartwatch and the Smartphone are sending the activity data and health data from the customer to our servers (push)
* Our Servers proactively send the individual meal proposals to the customer's devices (push)
* When the order is processed, we send the order with all the details to the food delivery company (push)
* The Nuki bridge initiates the command to the lock to open or close the door (push)
* The Amazon Echo sends the entered voice command from the delivery guy in order to process the commands (push)

**Overview of all the pull connections:**
* The server pulls the current activity data and health data from the customer (pull)
* The server pulls the geolocation of the customer in order to calculate the arrival time (pull)
* The server pulls the location of the delivery guy bringing the food (pull)
* The deliverer's smartphone is pulling the authentication token from the NFC tag in front of the door (pull)
* The Nuki bridge is pulling the current lock status from the Nuki lock.

## Data Transport

When looking at the data transport we see that we have the following kinds of transport: 
* **Streaming**
  * The data exchange between the smartwatch and the smartphone is constant and always present. 

* **Bulk**
  * The server and the smart devices of the customer exchange much data in defined intervals. 
  * The communication between the Amazon Echo and the internet or its servers are also bulk although they happen in 
    undefined intervals, a bigger amount of data is exchanged.
  * Communication between the delivery company and our servers.

* **Sporadic**
  * The communication between the NFC tag and the deliverer´s smartphone
  * The communication between the Nuki bridge and the Nuki lock
  * The communication between the Nuki bridge and the internet  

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