# Why
Currently there are no external log support, and it makes it difficult to investigate or implement new features.
I'm working on console.re support: https://console.re/
But in the meantime, the only way to collect enough logs would be to run the app from the command line

<br/>

# Requirements
GIT, NodeJS, and Homey must be installed on a computer.

For windows :
- Install GIT: https://git-scm.com/download/win
- Install NodeJS: https://nodejs.org/en/download/
- Start a command interface : cmd.exe
- Install homey client: npm i -g homey
- Log into homey client: homey login

<br/>

# Building and running the app in dev mode
- Start a command interface : cmd.exe
- clone the github repository: git clone https://github.com/Baldhor/Homey-ESPhome-Enhanced.git
- Go inside ESPhome folder: cd Homey-ESPhome-Enhanced
- Install dependancies: npm i
- Run the app in dev mode: homey app run

Use CTRL+C to leave the dev mode, you will need to install again the app from the homey store, but your configuration will be fine (you will not lose your devices!).
