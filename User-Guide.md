# DISCLAIMER
All screen captures are based on a web browser, but it apply to your phone Homey application too.

The Wizard session can sometimes abruptly 'break', that's because Homey handle a 'timeout' ...

Everytime the configuration is loaded / reloaded, it can take a few seconds (usually 5).

<br/>

# Form validation
All pages including forms (group of fields the user can input into) work out the same way.

The principles are described in the page [Edit physical device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-physical-device-page).

<br/>

## Field format validation
All input fields include constraints (format, required or not, ...).

Only the unusual constraints are listed here.
> I'm not going to teach you the format of an IP address!
* Physical device NAME:
    * Start by a letter
    * Can include upper case, lower case, number and space
    * No special characters like '-', '/', '_', ...
* Virtual device NAME:
    * same as physical device name
* Encryption key:
    * Refer to ESPhome documentation: https://esphome.io/components/api.html

<br/>

# Access the Wizard
![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/760b2ff2-5481-4c96-80f0-f6af09115058)

> Yes, that's 5 clicks just to open it ... I'm not responsible for Athom BV user experience

<br/>

# Main page
This is the main page which open when you start the Wizard.
* It loads all your configuration, so it can takes a few seconds to appear
* The first time, it also loads all the HTML, javascript and so on, so it can be long ...  (up to 10/15 seconds)

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/99eddf71-3be2-4e2c-acdc-7e40de6085f5)
1. Those advices only appear after migration from the old Wizard to the new one
* New users will not experience them
* Old users need to rename all their physical devices to get ride of it
> They have been named 'migrated\<n\>' during the migration from the old Wizard ...
2. Link to this Wiki
* You are there, keep reading :)
3. Go to page [Manage your virtual devices](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#manage-your-virtual-devices-page)
* Hint: manage!
4. Go to page [Manage your physical devices](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#manage-your-physical-devices-page)
* Hint: manage!
5. Simple shortcut to page [New physical device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#new-physical-device-page)
* It allow you to quickly **connect to a new physical device**
6. Simple shortcut to page [New virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#new-virtual-device-page)
* It allow you to quickly **add a new virtual device**
7. See [bearer token limitations](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki#bearer-token-limitations) chapter

<br/>

# Manage your virtual devices page
This page summarize your physical devices and virtual devices.

It's where you really start to manage your configuration and all your virtual devices.

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/12db6c5b-4c79-4b76-a96d-99c7394f15d3)
> Yes I know, the 'available' are not aligned ... I'm not a CSS expert sorry :)
1. Go back to page [Main](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#main-page)
* It will force reload your configuration, but the 'new' physical devices will not be lost
2. Go to page [New physical device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#new-physical-device-page)
* It allow you to quickly **connect to a new physical device**
3. Current list and state of your ESPhome physical devices
* If a physical device is unavailable, you should go repair it through the page [Manage your virtual devices](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#manage-your-virtual-devices-page)
* If a physical device is 'new' (unused), the Wizard will forget about it when you close the Wizard
4. Go to page [New virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#new-virtual-device-page)
* It allow you to quickly **add a new virtual device**
5. Current list and state of your virtual devices
* Only show a limited amount of information to keep the list 'small'
6. Go to page [Edit virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-virtual-device-page)
* The starting point to check the details of a virtual device, modify or delete it!

<br/>

# Manage your physical devices page
This page help you manage your physical devices.

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/55c9f2bc-5012-4f65-859b-216504d1a5df)
1. Go back to page [Main](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#main-page)
* It will force reload your configuration, but the 'new' physical devices will not be lost
2. The name of your physical device
* It makes it easier once you have a long list to recognize them
3. The state of your physical device
* Only show a limited amount of information to keep the list 'small'
4. Go to page [Edit physical device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-physical-device-page)
* Hint: edit!
5. Collect debug info for further investigation
* It will collect lot of information and make them appear in a text area (see point 6)
> Passwords and Encryption key are filtered, so don't be worried!
6. The collected debug info
* You can copy the whole field and join it in an issue so I can "fix it" :)
> It will appear only after you clicked a link as described in step 5

> No, it cannot be copied directly to the clipboard, Athom BV made it forbidden (or at least didn't authorize it)

> So you need to select and copy the value yourself

<br/>

# New physical device page
This page help you connect to a new physical device.

Newly added physical device will be available for use in one (or many) virtual device(s).
> If you end your Wizard session before using them, the application will 'forget' them

Refer to page [Edit physical device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-physical-device-page)
> It's actually the same page, but with a different title and processing when you click the apply button

<br/>

# Edit physical device page
This page help you modify your physical device: name, ip address, port, encryption key and password can all be modified!

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/e994585e-7e9d-4299-a759-4432f586e041)
1. Go back to page [Manage your physical devices](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#manage-your-physical-devices-page)
* If there are unapplied modification(s), a popup will ask you to confirm
2. The details of the physical devices, with the fields you can modify
* Grey bounded fields are editable
* Red bounded fields are invalid
3. The error and warning messages
* Red message(s) means there are an invalid field (red bounded), you need to fix the issue
* Orange message(s) are a warning: in this capture, it's a security advice, you can ignore it or not (it's YOUR responsability)
4. Apply your modification(s)
* Actually, this link will not appear if there are an error message (ie. a red bounded field!), I modified manually the capture to make it appear
* Your modification(s) will be applied, the configuration reloaded, and go back to page [Manage your physical devices](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#manage-your-physical-devices-page)
> If there are an error, a popup will warn you, and the page will not move ... try again?

Wonder about field format? Refer to [Field format validation](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#field-format-validation)

<br/>

# New virtual device page
New virtual device page ... I think you got the point, right?

As a first step, you need to give it a name, a zone and a class!

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/167897e3-9bb6-42c5-b284-4ef07c397649)
1. back ... I need to explain once more?
2. Choose a zone/class for your device
* Zone
    * By default, it use the zone from which you started the Wizard
    * If you input your bearer token in the [Main page](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#main-page), you will be able to pick a zone from a list
* Class
    * All I can say is that my 'cover' were not recognized correctly by Google Home until I set the class 'blinds'
    * The documentation from Athom BV is very limited: https://apps-sdk-v3.developer.homey.app/tutorial-device-classes.html
    * If you understand all the hidden secrets of each class, please write a wiki ... **and send me the link!**
    * Otherwise, be logical and/or test them all one by one => the Wizard make it easy, enjoy!
3. Just an overview of the possible class to choose from
4. Apply the modification(s)
* It will reload the configuration and go to page [Edit virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-virtual-device-page)

<br/>

# Edit virtual device page
This one is going to be complicated to explain, sit down, breath, ... :)

It starts all the same as the page [New virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#new-virtual-device-page)
> You can modify the name, zone (if bearer token is set ..) and class of the virtual device!
But you can also add and modify capabilities!
> Hint: the edit capability page allows to delete a capability!

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/158eedfb-b5fd-4066-86ef-c9f639937e7f)
1. back ... I need to explain once more?
2. Choose a zone/class for your device
* Zone
    * By default, it use the zone from which you started the Wizard
    * If you input your bearer token in the [Main page](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#main-page), you will be able to pick a zone from a list
* Class
    * All I can say is that my 'cover' were not recognized correctly by Google Home until I set the class 'blinds'
    * The documentation from Athom BV is very limited: https://apps-sdk-v3.developer.homey.app/tutorial-device-classes.html
    * If you understand all the hidden secrets of each class, please write a wiki ... **and send me the link!**
    * Otherwise, be logical and/or test them all one by one => the Wizard make it easy, enjoy!
3. Just an overview of the possible class to choose from
4. Apply the modification(s)
* It will reload the configuration and go to page [Edit virtual device](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/User-Guide#edit-virtual-device-page)
5. Go to page New capability
* Allows to add a new capability
6. Details of an existing capability
7. Go to page Edit capability
* Allows to edit the capability

<br/>

# New capability page

<br/>

# Edit capability page
