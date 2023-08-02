Welcome to the Homey-ESPhome-Enhanced wiki!

# About this project
This project aim to provide ESPhome ([esphome.io](https://esphome.io/)) support to Homey.
It was original written by Robin van Kekem (https://github.com/Inversion-NL/Homey-ESPhome) but published in Homey store by someone else ...

I was looking to connect Homey to my ESPhome device using MQQT until I found this great app, and discovered how efficient the native api is compared to MQTT ... however it was missing cover support. So I made my own fork!

Few weeks later, I end up owner of the app on the Homey store, and so I released my first version 0.3.0.

# About previous release
I have no idea about the content of the 0.2.0 release and it was not in the github repository I forked!
As such, the update to release 0.3.0 may break a few things for a few of the current users.

Hopefully, we can work together to correct whatever issues come up because of this.

# About release 0.3.0
Based on the original github repository with version 0.1.1.
I updated the native api version to be compatible with newest functionnality of ESPhome.
Compatibility doesn't means all functionnalities will be usable from Homey, I add to write about 80 lines of code to support cover!

In the process, I also:
- modified the code to ignore entities (ESPhome term!) with a disabled by default, it may impact a few users!
- added a lot of logs
