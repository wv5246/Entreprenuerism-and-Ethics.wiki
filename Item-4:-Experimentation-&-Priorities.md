Item 4 : Experimentation & Priorities
# A. Experimentation (to test OKRs of Strategry)
## Experiments
* Testing blood scanners in different parts of the body to see if placement matters
* Create various versions of an app to connect to the scanners and readers in our prototypes. Try visually based information (graphs, heart monitors) vs statistics
* Trying blood scanners vs heart rate and body temperature readers on the same body over time and checking which is more efficient
* Using different cleansing items to prevent infection from a finger-prick sepsis detector
* We should test people with different blood types and blood-related illnesses other than sepsis to see hows it affects them


## Prototypes
* A blood-sample sepsis tester requires high level technology, but sepsis can be detected through other methods. For our prototype, we will use Arduino UNO, a popular open source microcontroller board that can be paired with a breadboard and programmed using Arduino’s own IDE using its open sourced programming language. Four sensors will be used for this initial prototype — they will detect pulse, skin temperature, flex, and Bluetooth.
* The pulse sensor will be obtained from World’s Famous Electronics on Sparkfun. Installing the sensor’s library from its website is essential in programming the sensor. For example, its library can easily program the sensor to find the beats per minute after connecting it to the breadboard. 
* The skin temperature sensor we will use is created by the e-textile device-producing company LilyPad, and will also be obtained from SparkFun. In order to connect the skin temperature to the breadboard, Alligator Clip Jumpers will have to be connected to Male Jumper Wire. The only change that we will need to make in the initial code is the voltage, which will change from  3.3 V to 5.0 V, to match the voltage supplied by Arduino.
* For the Flex Sensor, the program on SparkFun records breathing rates by placing it on the upper body so that when the person inhales, the sensor measures how much the sensor flexes. Within the program, the Arduino function of milliseconds() provides records times between the sensor flattening and flexing.
* For the Bluetooth sensor, a simple HC-06 Bluetooth Module can be used. It has four pins, for power and connection that allows for wireless serial communication. Whatever is printed in the serial monitor of Arduino is sent through the Bluetooth sensor.
* To summarize, all four sensors will be connected to a breadboard and Arduino will successfully allow communicating with a mobile app.
* For a blood-scanner prototype, we will aim for a non-invasive format. Instead of finger-pricking, our device will use a laser created through a fiber optic cable, which could look at the user’s blood when their skin is pressed against the device. More specifically, it uses a light source and a photo-detector at the surface of skin to measure the volumetric variations of blood circulation. This technology was created in 2018 by a group of researchers at the University of Missouri and MIT. The prototype will be a foldable device, with the top being a screen showing the results, and the bottom being the scanner, which the user keeps their finger or wrist on in order for the device’s scanner to look at the blood. Other devices with this technology require the user to keep their hand on the scanner for one minute, but we will look to cut the time by half.The prototype will be run by a battery, which we hope to have a 3-year lifespan. One feature this prototype could have is the statistics of every scan could be sent to our company in order for us to improve the device’s accuracy.
## Tools
* Customers who can help test our prototypes
* Prewritten programs to assist our scanners and body performance
* Technology kits that can help easily set up prototypes

## Customers
* Placing sepsis stations in pharmacies
* Send kits to customers who are willing to test our product. We can use these people to help vouch for our product’s success in marketing
* Set up a website to allow potential customers to give input for improvements the the product

restate your Strategy from the Business Proposal in terms of a series of experiments that the company will perform to test ideas.EXPRESS in DETAIL how you can cheaply create prototype (does not have to be functional...think outside box) to use in your experiments. Tell what TOOLS can you use to create your experiments. Tell how can you involve potential customers in your experiments. These Experiments will implement the measurables to see if you are successfully achieving your goals (OKRs)
# B. Priorities
* Testing blood scanners in different parts of the body to see if placement matters
* Trying blood scanners vs heart rate and body temperature readers on the same body over time and checking which is more efficient
* We should test people with different blood types and blood-related illnesses other than sepsis to see hows it affects them

Give which experiment/hypothesis you will test first --as it is a high priority
 