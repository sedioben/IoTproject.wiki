In the Ideation section, we thought about which specific scenes are crucial to point out our solution idea and the regarding IoT concepts for our lab environment. Since we identified up to several process steps in the Come'N'Eat Service for our user and deliverer, we decided to set up three scenes to show the first prototype.

Therefore we have decided to explore the following three scene setups:

1.  Choose the Meal: _Using the app to choose a meal and start an order._
2.  Enter the home: _As deliverer entering the receiver home via Smart lock and NFC authentication._
3.  Get Information by Alexa: _As deliverer getting information on where to place the food._

***

**Choose Your Meal**

Based on the user's personal profile, the user receives meal suggestions on their smartphone or smartwatch. Thereafter the user decides for a meal that he or she would like to eat when arriving at home.

_Order_          |  _Conirmation_
:-------------------------:|:-------------------------:
![](https://github.com/sedioben/IoTproject/blob/master/MealOrder.jpg)  |  ![](https://github.com/sedioben/IoTproject/blob/master/MealOrder2.jpg)

**Enter The Home**

The deliverer is at the front door at the customer's house. With the deliverer's smartphone, it authenticates the order and the deliverer via NFC at the door. Thereafter automatically the smart lock opens.

_Authorization Pending_          |  _Authorization Successful_
:-------------------------:|:-------------------------:
![](https://github.com/sedioben/IoTproject/blob/master/Authentication%20Pending.jpg)  |  ![](https://github.com/sedioben/IoTproject/blob/master/Authentication%20Successful.jpg)

**Get Information by Alexa**

When the deliverer is entering the apartment, the deliverer has to say the phrase "Alexa, I am deliverer". Amazon Alexa will respond, greets the deliverer and coordinates the deliverer where to place the food and drinks.

_Voice Coordination_          | 
:-------------------------:|
![](https://xinnomixstore.ch/856-large_default/amazon-echo-dot-3-gen-intelligenter-lautsprecher-mit-alexa-anthrazit-stoff.jpg){ width=50% }|
[Alexa Skill Routine](https://github.com/sedioben/IoTproject/blob/master/Alexa%20Skill%20Lieferant.m4a)|

# Come 'N'Eat

1. Data Collection for Recommendation Engine
2. Trigger Order 
3. Backend service communicates with delivery service
4. Food Delivery Coordination 
   - Feedback from Supplier (Food Availability)
   - Coordination with Driver
5. Tracking of Driver
6. Driver Authentication via NFC at Front Door
7. Authorization of Entry via Smart Lock
8. Smart Lock triggers Alexa Skill 
9. Alexa Skill coordinates with Driver 



