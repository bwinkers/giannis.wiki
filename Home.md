# Giannis, the ultimate defender

## Open Source smart eBike navigation, tracking and security platform

This wiki will provide information on how to assemble an advanced navigation, tracking and security alerts using a Raspberry Pi and 4g LTE services. The initial version should run under $200 and will work from a 4G network connection. 

Once all the features are in place, I'll look at using a 4G [hat](https://www.raspberrypi.org/blog/introducing-raspberry-pi-hats/) to gain access to all 4G LTE phone and network features. There's a lot to decide there, do I want Cat 1, Cat 4, Cat M1, etc. That decision isn't just based on "what would work best". It's driven largely by what existing hardware offerings can do and what the 4g providers offer. For example, Cat M1 sounds great, but the Verizon plan limits GPS updates to 60 per month. If some thief is riding my bike, I want GPS updates every 60 seconds, or sooner.

I've looked at available tracking solutions and none offer the features I want.


## Platform

I'm starting with the Raspberry Pi but would like to see it on an Arduino down the road for lower cost and lower power draw.
I might need the local compute power to do some of what I want.

The system should look at a number of variables to determine the appropriate action.
That action could be increasing or decreasing the security posture, which affects the power draw and the alerts sent.

The system will assume a 12v power supply of sufficient amperage is available. An inexpensive buck converter can bring any ebike battery's voltage down to 12v cheap and easily. Additional buck converts would provide that various other voltages needed for Pi and sensors. I'm installing conventional motorcycle LED turn signals on my trike and want to be able to trigger those when under alarm, so I want a full 12v available. Avoiding those, it could be possible to get by with buck converter straight to 5v


## Form Factor

This is geared towards use on an electric trike. Space and power are both requirements, and eTrikes provide both.

The smaller, the better, but the initial prototype will be whatever it ends up being. Decisions like whether I want the touchscreen attached to the device or not, etc. affect that. 

I'm shooting for something shoebox size or smaller for wiring everything together the first time.

### Power Draw

My bike has its own dedicated solar-powered charging station and I live in a desert, so power is plentiful.
I may make an initial decision about sustained power draw while parked that others can't.


## Features 

### Cloud Enabled

The data gets uploaded ASAP so if the bike goes offline we have as much to go on as possible.

The system gently notify me gently when it first senses danger. 
It will escalate alarms as quickly as the thief is escalating their attack. 
If it is not really an attack, it can assure that things are back to normal.

Live video and audio can be immediately upon receiving an alert.

Any video or audio can be tagged for easy retrieval later.

The device speakers and screen can be used to directly interact with e thief.

Lights and alarms can be triggered (or not) remotely. 
Having a human involved can reduce false alerts that dull the neighbors to the alarm.
It also allows an opportunity to go out and address the situation directly without alerting the thief.



Assuming the thief hasn't removed or subverted the tracking, I want to get 

### GPS Navigation

I want the same Google Maps experience as my Android phone on a much larger screen.

### GPS Tracking

While moving, all my routes should be saved in the cloud with 5 second or 50foot granularity, whichever comes first.
If there is no movement, the updates can slowly move back to every 5 minutes or so.
The updates can be batched before sending to the cloud.

### Monitoring and Alerts

The system will constantly evaluate a number of variables and determine when to send alerts. It will send monitoring and system information to the cloud every 5 minutes.

The alerts may be triggered by software running on the Pi or by software processing information in the cloud.

### Entertainment

I currently listen to Amazon Music on my phone, played through bluetooth speakers on the bike.
If I could drop reliance on my phone for that, it would be a gain. I'm pretty sure there is no way to use my DRM music source.




## Situational Awareness

The system should be aware of the current situation and act accordingly.
There are various inputs we can look at in determining the correct security posture.

* If parked in a known secure area, the system can relax to preserve battery life. 
* If my bluetooth device is within range, the system can relax the posture.
* If my bluetooth device is within range, and I've greeted the system it can't stop alerting.
* As soon as bluetooth goes out of range, the system should go back into alert mode.
* If the system is pretty sure the bike is being stolen, it can max out network plans. I'll take an overage on my bill over losing my bike.
* If the system determines it has been stolen for a while, it should go into a battery conservation mode.


## Sensors / Inputs

* Motion sensor - improve security posture when motion is detected
* Tilt sensor - has the angle of the bicycle changed
* Vibration sensor - have small movements detected
* Accelerometer - considered with tilt and vibration sensors
* Flame/smoke detection - did my battery catch fire
* GPS - where exactly is the bike
* Camera - 360 degree view of what is around the bike, live-streamed video
* Microphone - what are the thieves saying, do I hear an angle grinder
* Photo sensor - did I leave the garage light on, is someone using a flashlight
* Temperature - is the bike more likely in an air-conditioned building or the back of a truck in the sun
* Voltage meter - is the battery charged, is the solar charger working
* Bluetooth - Device sensing (and communication)
* RFID - Cheaper "device" sensing, proximity alerts in multiple locations
* Facial recognition - considered with bluetooth and RFID. If it doesn't "look" like me, ask for something I "know" not something I "have". If someone jacks my phone and wallet, I still want the system defenses up.
* Biometric - Fingerprint scanner, "something I have" like bluetooth and RFID, but much harder to lose
* PIN pad - override bluetooth, RFID, facial recognition with "something I know"
* Continuity tester - run current through a cable lock to know if it gets cut
* Moisture detector - not everything is IPX6, do I need to cover the bike

## Triggered Responses

* Live image/video/sound streaming to cloud
* SMS alerts (from cloud until 4G hat is implemented)
* Email alerts
* Automated voice alerts
* Alarm(s)
* Flashing lights
* Cut power connection
* Smoke


## Requirements

1. Network connectivity needs to be abstracted. It's OK, if some features can only work on specific networks.
