# Concept
To understand the concept of ESPhome custom capabilities, you need to understand a few things, and constraints!

<br/>

### Reminder
![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/b7fa319f-2bcf-4f5a-9fad-9cd31032f0e7)
> Picture taken from [Homey Apps SDK](https://apps.developer.homey.app/the-basics/flow)

<br/>

### Disclaimer
Athom BV (distributor of Homey) can sometimes be annoying to be honest ...
They made the possibility to have several times "most" of the capabilities (see below), but they "forgot" to allow filtering on them.
The results is that the custom capabilities trigger, condition and action cards will appear even if you don't use them!

> That's just a visual pollution, but it's still annoying

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/73eee949-b17d-4f6b-9dbb-27cd8d0bedee)

> In the above screen capture, the last two should not appear, as the concerned capability doesn't exist on this device.

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/7c9502a3-1e71-4ccc-a105-543b34145198)

> As you can see, it doesn't propose any "capability" to choose from.

<br/>

### Index and Title
When a capability is used several times, to distinguish each of them, Homey use an "index" => unique capability identifier

Let's say the capability "measure_temperature" is used twice in the **same** device.
By default, they will be indexed as follow:
- measure_temperature
- measure_temperature.2
> Note the ".2" suffix, it's important!

Actuallly, in Homey, the index can be a "name" instead of a number!

In ESPhome for Homey Wizard, you can set an index for all the capabilities, even if you use it only once.
As such, the capability could be:
- measure_temperature.indoor
- measure_temperature.outdoor

It can be very practical from programming point of view.
But from "user" point of view, it's still meaningless ...
> In Homey, the name of the capability will be based on the capability "type" (ie. measure_capability).
> You will end up with a lot "Temperature" capabilities, which is disturbing!

**And that's where "title" come to help**
In ESPhome for Homey application, you can also specify a title for each capabilities!

It will make it easier to distinguish the capabilities from each others from a "user" point of view.

<br/>

### Custom capabilities and Index
> Seriously Baldhor, why you annoy us with such concept!?
Trust me, if I could avoid it, I would ...

Homey only handle "device" level cards (trigger, condition and action), the "capability" level need to be handled at execution time.
At least that's true for "custom" cards, Homey itself is cheating for their own cards!

The end result is that all the custom cards will ask you to select the concerned capability:

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/40b011ce-39d8-409f-96a2-b9fbd35e35b8)

> This selection will ask you to select a capability by "title", so you should always set one in the Wizard

> Maybe I should make it mandatory ...

<br/>

### However, Index is important!
Let's say you have a device which can be set to have a min temperature, a max temperature, and report a current temperature!
You would expect to have all three inside the same UI component?

In Homey, the thermostat ui component is limited to a current temperature and a target temperature!

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/81b02978-1bbf-4993-8b89-ad33821a1617)

So in practice, to solve your need, you probably would do something like this:
1. Make the native capability "current temperature" match with "measure_temperature"
2. Make the native capability "current temperature" match with "measure_temperature" => Yes a second "measure_temperature"!
> Let's talk about how Index will be important just after
3. Make the native capability "min temperature" match with "target_temperature"
3. Make the native capability "max temperature" match with "target_temperature" => Yes a second "target_temperature"

I think you got the point, to make "one" measure_temperature and "one" target_temperature appear on the same thermostat UI component, they must have the same "index".
So actually, what you want is:
- measure_temperature.min
- target_temperature.min
- measure_temperature.max
- tartget_temperature.max

And you will obtain, 2 nice thermostat in your device, one for min, and one for max.
> both will indicate the current temperature!

You still need to set some title to make it nice :)
> But the key point in this use case was to use index to match measure_temperature and target_temperature together!

<br/>

# ESPhome Text
This capability can be used if the native capability is of type **text** and cannot be modified (read only).
> You can use it if the native capability can be modified, but you want to make it forbidden.

It will appear like this on your device:

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/b4963c0a-e9a4-434e-ab73-d8b39e4b79ac)

**The cards associated allows to input the "value" (no constraints).**
> And there are no action card!

<br/>

### Trigger cards
- esphome_text_changed: new value is available as a token

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/241ffee1-8179-4bf9-b55c-87193ac8c990)

- esphome_text_changed_to: trigger only if new value is (or isn't) the one expected

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/90546302-a821-47f3-9a76-cd52aabda9b4)

<br/>

### Condition cards
- esphome_text_condition: check if the current value match the condition

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/099dd391-2def-40bf-847b-c221a084713c)

<br/>

### Action cards
- _none_

<br/>

# ESPhome Select
This capability can be used if the native capability is of type **text** and has a list of authorized values.

It will appear like this on your device:

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/141cf4b3-913f-4701-85d4-a2a9a819dbf4)

**The cards associated allows to select the "value" from a list.**

<br/>

### Trigger cards
- esphome_select_changed: new value is available as a token

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/d8a14e71-3a47-4d6a-9ab9-927c051cc4f7)

- esphome_select_changed_to: trigger only if new value is (or isn't) the one expected

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/3d14e1dd-a80c-43a6-b70f-2511504dfbd0)

<br/>

### Condition cards
- esphome_select_condition: check if the current value match the condition

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/0a04d734-6d03-4ca3-8142-119eb25ba7b1)

<br/>

### Action cards
- esphome_select_setvalue: modify the current value

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/936cfacb-beb2-4303-82e2-ca28bb532590)

<br/>

# ESPhome Custom Enum
This capability will be proposed **only if** I defined a capbaility with exactly the same values as the native capability!
> In Homey, the values of an enum capability cannot be dynamic, it has to be implemented for each case (one by one ...)

It will appear like this on your device:

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/3193b06e-9fc0-4001-a34c-b939a7f9b59d)

**The same cards as ESPhome Select can be used**

<br>

If you need a custom enum for your specific use case, you can open a [Custom Enum Request](https://github.com/Baldhor/Homey-ESPhome-Enhanced/issues/new?assignees=Baldhor&labels=custom_enum&projects=&template=custom_enum.md&title=%5BCustom+Enum+Request%5D+xxx)
> It will cost you a beer!

<br>

### esphome_enum_test_AA
**This one is only for test purpose**

supported values: "one", "two", "three"

<br>

### esphome_enum_custom_fan_mode_AA
supported values: "1", "2", "3", "4", "5", "Automatic"

<br>

### esphome_enum_custom_preset_AA
supported values: "Normal", "Powerful", "Quiet"

<br>

### esphome_enum_fan_mode_AA
supported values: "auto", "low", "medium", "high", "quiet"

<br>

### esphome_enum_horizontal_swing_mode_AA
supported values: "auto", "left", "left_center", "center", "right_center", "right"

<br>

### esphome_enum_horizontal_swing_mode_AB
supported values: "Left", "Left/Center", "Center", "Center/Right", "Right", "Wide", "Spot", "Swing"

<br>

### esphome_enum_mode_AA
supported values: "off", "heat_cool", "cool", "heat", "fan_only", "dry"

<br>

### esphome_enum_swing_mode_AA
supported values: "off", "both", "vertical", "horizontal"

<br>

### esphome_enum_custom_fan_mode_AA
supported values: "swing", "auto", "up", "up_center", "center", "down_center", "down"

<br>

### esphome_enum_vertical_swing_mode_AA
supported values: "swing", "auto", "up", "up_center", "center", "down_center", "down"

<br>

### esphome_enum_vertical_swing_mode_AB
supported values: "Up", "Up/Center", "Center/Down", "Down", "Swing"

<br>

# General notes
1. I'm currently unsure if a modifiable "esphome_text" capability is necessary, but if needed I can add it (compared to esphome_select, it's easy ...) => esphome_text_modifiable?