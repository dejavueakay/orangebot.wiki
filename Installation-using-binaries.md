# Linux and Mac OS

1. Download and unzip the appropriate binary (x64 / x86) [from here](https://github.com/dejavueakay/orangebot/releases) and set execute permissions:

```
mkdir orangebot && cd orangebot
wget https://github.com/dejavueakay/orangebot/files/1848965/orangebot_v3.0-beta.1-LINUX-x64.zip
unzip orangebot_v3.0-beta.1-LINUX-x64.zip
chmod a+x orangebot
```

2. Set up your config.json file and run your bot for the first time:

`./orangebot -i config.json`

use the `-i` flag to pass your own ini file to the bot. If `-i` flag is not set, the bot will default to `config.json`.

See [this link](https://github.com/dejavueakay/orangebot/wiki/Run-OrangeBot-permanently-using-node.js) for making the bot run permanently.

# Windows

1. Download the appropriate archive and unzip it:

* [Windows x64](https://github.com/dejavueakay/orangebot/files/1848969/orangebot_v3.0-beta.1-WIN-x64.zip)
* [Windows x86](https://github.com/dejavueakay/orangebot/files/1848969/orangebot_v3.0-beta.1-WIN-x86.zip)

2. Set up your config.json file and double click orangebot.exe. If you want to pass arguments (i.e. for specifying another config.json through -i), you will have to run the bot from a command prompt.
