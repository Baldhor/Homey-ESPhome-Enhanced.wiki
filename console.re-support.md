# What is consoleRe
ConsoleRe is a web application available for free which allows to collect and watch logs as they go.

By default, the only way to acceSs the logs of a Homey application is to [run it in "developper mode" using "homey app run" command from the cli](https://github.com/Baldhor/Homey-ESPhome-Enhanced/wiki/How-to-run-the-app-from-command-line).

**Usage of console.re is for **private** and **occasionnal** use, do not keep the functionnality enabled if you do not need it!**
> console.re will de disabled automatically after 2 days of continious use

<br/>

# About confidentiality
Yes, logs can contains personnal data (ip address, and so on, ...) so it should not be activated constantly, but only for investigations!

When you activate the console.re functionnality, the application will publish ALL your logs to console.re on a channel you configured!

console.re is a "public" web site, anyone can access your logs, if them find your channel!
> Try to make YOUR channel unique and not obvious => avoid console.re/Baldhor :)

That said, the following informations are filtered out from te logs **BEFORE** sending them to console.re:
- password
- encryptionKey
- bearerToken

In my opinion, those are the most important to protect, nobody care about your IP address and port, or whatever
> Do not hesitate to open an issue to argue if you think something else should be filtered out!

<br/>

# Configuration
In the ESPhome application settings, you can enable or disabled console.re.

![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/f30474a3-0c57-43b9-b904-347141d799c3)

To activate it, you *must* configure a channel
> Try to make YOUR channel unique and not obvious => avoid console.re/Baldhor :)

The setting page show you the link to access consolre.re on your channel: console.re/\<channel>
> Just open it in a large enough screen (computer :))

Remark: Yes, the interface is ugly, it use the style from Athom BV (manufacturer of Homey), go blame them :) Maybe when I'm bored I will update it using the same style as the Wizard ...

<br/>

# Console.re sample
![image](https://github.com/Baldhor/Homey-ESPhome-Enhanced/assets/57640917/de1f175f-bd9b-47f2-8fca-b0867166358d)


