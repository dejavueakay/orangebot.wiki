# Linux

## Prerequisites
You will need to install nodejs + npm. Do not use a package manager since the most repos do not have npm included. Instead, use:

```
curl -sL https://deb.nodesource.com/setup_6.x | bash -
apt-get install -y nodejs
```

for debian based distributions (Ubuntu etc.). Use this for RHEL, Fedora, CentOS etc.:
```
curl -sL https://rpm.nodesource.com/setup_6.x | bash -
yum install -y nodejs
```

See [here](https://github.com/nodesource/distributions) for further help.


## Installation

1. Either download the zip archive and extract it:
```
wget https://github.com/dejavueakay/orangebot/archive/master.zip
unzip master.zip
```

Or clone the repository if you have git installed:

`git clone https://github.com/dejavueakay/orangebot.git`

2. Change into the directory:

`cd orangebot`

3. Install node dependencies

`npm install`

4. Set up your config.json file and run your bot for the first time:

`node orangebot.js -i config.json`

use the `-i` flag to pass your own ini file to the bot. If `-i` flag is not set, the bot will default to `config.json`.

See [this link](https://github.com/dejavueakay/orangebot/wiki/Run-OrangeBot-permanently-using-node.js) for making the bot run permanently.

# Windows

## Prerequisites

Follow this tutorial on how to install node.js and npm: [Tutorial](http://blog.teamtreehouse.com/install-node-js-npm-windows)

## Installation

1. Download the archive and unzip it: [master archive](https://github.com/dejavueakay/orangebot/archive/master.zip). 
2. Create a folder `orangebot` in your Documents folder and unzip all the files into that directory.
3. Hit Windows Key + R and type in `cmd` to open up a command prompt. 

# Mac OS

## Prerequisites

Follow this tutorial on how to install node.js and npm: [Tutorial](https://coolestguidesontheplanet.com/installing-node-js-on-macos/)

## Installation

1. Download the archive and unzip it: [master archive](https://github.com/dejavueakay/orangebot/archive/master.zip). 
2. Create a folder `orangebot` in your Documents folder and unzip all the files into that directory.
3. Hit CMD + Space to open up spotlight, type in "Terminal" and open it.
4. Type in `cd Documents/orangebot` to change the directory.
5. Type in `node orangebot.js` to start the bot.
