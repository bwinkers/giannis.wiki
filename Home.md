Welcome to the Giannis, the Open Source smart eBike and security platform!

This wiki will provide information on how to assemble an advanced navigation, tracking and security alerts using a Raspberry Pi and 4g LTE services. The initial version should run under $200 and will work from a 4G network connection. 

Once all the features are in place, I'll look at using a 4G hat to gain access to more features. There's a lot to decide there, do I want Cat 1, Cat 4, Cat M1, etc. That decision isn't just based on "what would work best". It's driven largely by what existing hardware offerings can do and what the 4g providers offer. For example, Cat M1 sounds great, but the Verizon plan limits GPS updates to 60 per month. If some a-hole thief is riding my bike, I want GPS updates every 60 seconds, or sooner.

I've looked at available tracking solutions and none offer the features I want.

## Requirements

1. Network connectivity needs to be abstracted. It's OK, if some features can only work on specific networks.

## Expected Behavior

### Situational Awareness

There are various inputs we can look at in determining the correct security posture.

* If parked in a known secure area, the system can relax to preserve battery life. 
* If the system is pretty sure the bike is being stolen, it can max out network plans. I'll take an overage on my bill over losing my bike.
* If the system determines it has been stolen for a while, it should go into a battery conservation mode.

## Sensors

* Motion sensor - improve posture when motion is detected
* Tilt sensor - has the angle of the bicycle changed
* Vibration sensor - have small movements detected
* Flame/smoke detection - did my battery catch fire
* GPS - where exactly is the bike
* Camera - 360 degree view of what is around the bike, live-streamed video
* Microphone - what are the thieves saying, do I hear an angle grinder
* Photo sensor - did I leave the garage light on, is someone using a flashlight
* Temperature - Is the bike more likely in an air-conditioned building or the back of a truck in the sun

## Triggered Responses

* Live image/video/sound streaming to cloud
* SMS alerts (from cloud until 4G hat is implemented)
* Email alerts
* Automated voice alerts
* Alarm(s)
* Flashing lights
* Cut power connection
* Smoke



## Platform

I'm starting with the Raspberry Pi but would like to see it on an Arduino down the road for lower cost and lower power draw.
