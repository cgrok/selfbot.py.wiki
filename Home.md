
![](https://i.imgur.com/POFQ8gF.png)
## Installing Python

This is a self-bot written in the python programming language. So if you don't already have python correctly installed, you must install it. 

***__Steps to Installing the Self-Bot__***

`1.` Download the selfbot from the github page.
`2.` Extract the zip file to the desktop or wherever you want.
`3.` Open your terminal or cmd.
`4.` Navigate to the bot folder. i.e `cd desktop/selfbot-master`
`5.` Install all the requirements: `pip install -r requirements.txt`
`6.` Run the bot with `python bot.py` or on mac `python3 bot.py`
`7.` Enter your token.

***__Retrieving your token__***

`1.` Open Discord
`2.` Press Ctrl+Shift+i
`3.` Click "Application" tab
`4.` Expand Storage > Local Storage > <https://discordapp.com/>
`5.` Find "token" under "key"
`6.` Copy the text in quotes on the same row

***__Errors__***

***Does your terminal say `IMPROPER TOKEN PASSED`?***
You entered an incorrect token. Go to your `config.json` file in the `data` folder and fix your token.

***Does your terminal says something about `SSH CERTIFICATE`?***
This means that you are on a mac using python 3.6. To fix it, you have to accept some certificates somewhere.