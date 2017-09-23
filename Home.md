

## Python

This is a self-bot written in the python programming language. So if you don't already have python correctly installed, you must install it. When installing python, you *must* tick `add to path` so that you can use it in your terminal. Make sure you go with the recommended options as it installs `pip` for you. 


## Installing the self-bot

Now that you have python installed, you are good to go. Follow the steps below for a successful installation.

1. Download the selfbot from the [github page](https://github.com/verixx/selfbot/archive/master.zip).
2. Extract the zip file to the desktop or wherever you want.
3. Open your terminal or cmd.
4. Navigate to the bot folder. i.e `cd desktop/selfbot-master`
5. Install all the requirements: `pip install -r requirements.txt`
6. Run the bot with `python selfbot.py` or on mac `python3 selfbot.py`
7. Enter your token and prefix in the wizard.

## Retrieving your token
### PC
1. Open Discord, the Web App works too
2. Press Ctrl+Shift+i
3. Click "Application" tab
4. Expand Storage > Local Storage > <https://discordapp.com/>
5. Find "token" under "key"
6. Copy the text in quotes on the same row
7. Remove the quotes in Heroku

### Android
1. Download [this](https://play.google.com/store/apps/details?id=ai.agusibrahim.xhrlog) from the Google Play Store
2. Press the `>` icon at the top right
3. Type in `discordapp.com/login`
4. Log in
5. Press the 3 dots at the top right and click `XHR Logs`
6. You should see this
```
REQ:https://discordapp.com/api/v6/auth/mfa/totp
ARG:{"0":{"isTrusted":true}}
REAP:{"token":"your token here"} 
```
7. Copy your token
8. Remove the quotes in Heroku

### iOS
We have not found a working solution yet. If you found one, inform us in our Discord Server! 

### Errors
#### Does your terminal say `IMPROPER TOKEN PASSED`?
You entered an incorrect token. Go to your `config.json` file in the `data` folder and re-enter and fix up your token.

#### Does your terminal says something about `SSH CERTIFICATE`?
This error only occurs for people on macs that run python 3.6. To fix it navigate to your `Applications/Python 3.6/` folder and double click the `Install Certificates.command`