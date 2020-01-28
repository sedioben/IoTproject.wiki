## **Overview**
![](https://github.com/sedioben/IoTproject/blob/master/Communication%20Behavior.png)
## **Gateway`ing**

TEXT and Picture


## **Messaging**

When it comes to messaging, we often have both in our set up - push and pull. 

Here is an overview of all the push connections: 
* The Smartwatch and the Smartphone are sending the activity data and health data from the customer to our servers (push)
* Our Servers proactively send the individual meal proposals to the customer's devices (push)
* When the order is processed, we send the order with all the details to the food delivery company (push)
* The Nuki bridge initiates the command to the lock to open or close the door (push)
* The Amazon Echo sends the entered voice command from the delivery guy in order to process the commands (push)

Here is an overview of all the pull connections: 
* The Server pulls the current activity data and health data from the customer (pull)
* The Server pulls the geo location of the customer in order to calculate the arrival time (pull)
* The Server pulls the location of the delivery guy bringing the food (pull)
* The deliverer's Smartphone is pulling the authentication token from the NFC tag in front of the door (pull)
* The Nuki bridge is pulling the current lock status from the Nuki lock.

<br>

## Data Transport

When looking at the data transport we see that we have following kinds of transport: 
* Streaming: 
  * The Data exchange between the Smartwatch and the Smartphone is constant and always present. 

* Bulk:
  * The Server and the Smart devices of the customer exchange much data in defined intervals. 
  * The communication between the Amazon Echo and the Internet or its Servers are also bulk although they happen in undefined intervals, a bigger amount of data is exchanged.
  * Communication between delivery company and our Servers.


* Sporadic: 
  * The communication between the NFC tag and the deliverers Smartphone
  * The communication between the Nuki bridge and the Nuki lock
  * The communication between the Nuki bridge and the Internet  

When looking at the physical layers of communication between the individual components of 9to5connect, the choice for the method of the table reading information from the badge was between WIFI, Bluetooth and NFC. For our use case we only need those two components to communicate within a few centimeters and the badges only work as passive communicators, therefore we selected Near Field Communication for our prototype. The NFC reader of the table, and the LED nametags are both communicating with the Raspberry Pi via USB.

The application will then use IP and TCP for the communication with the company contacts database and email server which is then accessible for the users via HTTPS