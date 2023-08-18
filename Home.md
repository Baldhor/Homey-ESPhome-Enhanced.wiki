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
Compatibility doesn't means all functionnalities will be usable from Homey, I had to write about 80 lines of code to support cover!

In the process, I also:
- modified the code to ignore entities (ESPhome term!) with a disabled by default, it may impact a few users!
- added a lot of logs

# About release 0.5.x
This release deploy a new driver named "wizard", the old driver is deprecated!
The new wizard driver is a fuill rewrite of the application, more than 3000 lines of code!

The Wizard introduce many possibilites!

### What it **CANNOT DO**

- Cannot delete virtual device: This is restricted by Athom BV design! => use the virtual device setting screen to delete a device

### What is **LIMITED**
- You can change the settings (IP address, port, password) of a virtual device in the "setting view" of the virtual device, but it will not propagate to other virtual device associated to the same physical device. This can lead to inconsistency

### What **YOU** can do
- Add virtual device(s)
- Add capability to a virtual device (existing or new one)
- Modify the options associated to a capability (existing or new one)
- Remove a capability from a virtual device (existing or new one)

### What it does **FOR YOU**
- Update the capabilities of an existing virtual device with:
    - The physical device native capabilities => the wizard propose you to delete the incompatible capability
    - The configuration of the Wizard itself => the configuration may change overtime, so it's important to have a way to 'update'
- **To be implemented** When in new physical device mode, the wizard should propose a "default" configuration (ie. virtual devices with their capabilities). So you can just "confirm" or "modify" as you wish

