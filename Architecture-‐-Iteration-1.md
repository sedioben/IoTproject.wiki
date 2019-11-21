![Architecture: Rubi, the Robot (Iteration 1)](https://user-images.githubusercontent.com/40492979/42094686-d3bda026-7bb0-11e8-9d7b-7cfa24d085b3.jpg)

**Description:**

* Data Service Integration Layer:
The manufacturer service platform is additionally needed to guarantee a stable and smooth communication to the coffee maker.

* Process Engine Layer: 
The Process Engine Layer is responsible for the execution and optimization of a process set, which offers different processes based on credentials and circumstances. These credentials and circumstances are partly defined in the Business Rules Layer. _Example: We have different users using our machine. The process differs from their preferences in case of coffee._

* Business Rule Layer:
Different business cases need various business rules. The Business Rule layer contains rules for event- and exception handling, as well as various business cases & rules. _For example: We have the case, that the coffe maker is too hot, which makes it dangerous to use it in this condition. We define a rule where we set the maximum operation temperature and if the machine exceeds it, the rule prescribes that the machine has to cool down before it can be used again._

* Device Management Layer:
The Device Management Layer is used to connect IoT devices to IoT applications / platforms. In our case it connects the coffee maker to Rubi the Brewbot.