### Usually the cogs that come with the installation are good enough, but you might want more!
**This is for the [rewrite branch](https://github.com/verixx/selfbot.py/blob/rewrite)**
1. Navigate to `your github username/cogs` and click `Upload Files` at the top right
2. Drag in your cog file (should end with `.py`)
3. The cog should now appear when you do `[prefix]coglist`!

**This is for the [async branch](https://github.com/verixx/selfbot.py/blob/master)**
1. Navigate to `your github username/cogs` and click `Upload Files` at the top right
2. Drag in your cog file (should end with `.py`)
3. Navigate to `your github username/bot.py`
4. Find this line of code `_extensions = [` At Line 61 at the point of writing
5. Add a comma after the last entry. If it is `'cogs.mod'`, replace it with `'cogs.mod',`
6. Type in `cogs.<your cog name>`
7. If you have more than one cog to install, redo from Step 1.
8. Your `_extensions` should look something like this after adding a new cog: 
```py
_extensions = [

    'cogs.misc',
    'cogs.info',
    'cogs.utils',
    'cogs.mod',
    'cogs.mynewcog'

    ]
```
9. The cog should now appear when you do `[prefix]coglist`!

__**DISCLAIMER**__
Not all cogs from [Red Bot](https://github.com/Cog-Creators/Red-DiscordBot) or any other bot might work when hosting on [[Heroku]]    
Heroku has an ephemeral file system, which means that files reset to the state that they got pushed to the servers every 24 hours.