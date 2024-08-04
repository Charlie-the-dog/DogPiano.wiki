# Welcome to the DogPiano wiki!

## Project Roadmap

Bullet points are not meant to be in any particular order.

## V0.0

* Automatically launch dog treat using PWM to control the launch
* Power mechanism thru a 12VDC barrel jack wall connector
* Create simple mobile app to interface with mechanism
* Control when to launch treat via Bluetooth connection to app
* Design and use custom PCB
* With custom PCB, change motors to be controlled thru I2C instead of direct pin outs
* Allow customization of launch power in app
* Out of treat detection

## V1.0

* Wire a single (1) dog-friendly, press-able button to mechanism for input to the system
* Program button, when pressed, to play a single sound 
* Update PCB to support multiple buttons and speaker
* Add to program to play a sound 
* Button that matches played sound must be pressed in a certain time period to gate launching a treat
* App will control via user in its UI when sound is played for initiating process to dispense treat
* App may still support previous functionality from V0.0
* If button is not pressed within the certain time period, a sad tune will play to denote treat opportunity has been missed
* A success sound will be played when treat opportunity has been met, before launching treat
* Count treats and track calories
* Update PCB with SMD component, shrink to allow packaging in enclosure

## V1.1

* Wire up to five (5) more dog-friendly, press-able buttons to mechanism
* Program different sounds to each of the buttons
* Write software to randomize which sounds will be played (up to 3 at a time) to denote how many buttons should be pressed and in which order
* there will NOT be repeats in the random order of sounds at this time
* Add in software extra reward (treat) if buttons are pressed in fast succession, or if no mistakes were made 
* if buttons were pressed repeatedly, as long as the order is correct, it counts as a success

## V1.2

* Spend time to setup VSCode IDE instead of using Arduino IDE
* Automate the system to allow for daily scheduling of treat opportunities based on a configured amount and time frame (e.g. 5 opportunities between 8am-2pm)
* Enable more configuration settings to adjust the difficulty including but not limited to:
  * max/average/min number of random sounds to be played in an opportunity, 
  * more/less sounds to track and press buttons for over all opportunities 
  * more time to complete opportunity 
  * repeat the opportunity if failed, keeping the same sound combo (change if failed twice (2 times))
  * easier/harder sound combinations (e.g. repeat of button x3 vs repeats along with other buttons mixed in)

## V2.0

* Update PCB to include microphone and components that allow buttons to not be hard wired into mechanism
* Relocate buttons around the room/rooms to increase or decrease difficulty to complete the treat opportunity (and provide more or less exercise)
* Try to train an ML or Eigen model on dog barks to detect when a bark is heard
  * if a bark is detected, the mechanism will play the sad sound denoting a treat opportunity has been lost and -1 from the scheduled treats, if any.
  * Depending on false positive rate, could simply play the sound without actually reducing the opportunities until model has been improved
  * model can be turned off in UI app
* if a button has lost communication for some reason, it will be disregarded in future opportunities and an error will be communicated thru the UI/log in the app
* 3D printed enclosure(s)




