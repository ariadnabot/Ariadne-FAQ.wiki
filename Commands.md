Below you can find all avaible commands along with their required arguments.

**Please be aware that Ariadne will only support slash commands in the future. [Check out the Discord Blog](https://discord.com/blog/slash-commands-are-here)**

Ariadnes commands are split up into multiple categories: [`Configuration`](https://github.com/ariadnabot/Ariadne-FAQ/wiki/Commands#configuration), [`Star Conflict`](https://github.com/ariadnabot/Ariadne-FAQ/wiki/Commands#star-conflict), [`Utility`](https://github.com/ariadnabot/Ariadne-FAQ/wiki/Commands#utility)

***

### Configuration
You can configure the bot by using the configuration command.

**`/configuration view`** - View your current configuration.

**`/configuration timezone [timezone]`** - Select your timezone. Setting this to your timezone will result in correct notifications at the correct time for you. 

Ariadne uses the moment.js module -> [Click here](https://github.com/ariadnabot/moment-timezones/blob/main/timeZones.js) to see all supported timezones.

**If you don't set this (unless you actually live in acountry with the utc time) there will be notifications in the wrong time.**

**`/configuration gamenick [nickname]`** - Tell the bot your ingame name. This has currently no real use but it will be used in the future.


**`/configuration language [language]`** - Ariadne support the following languages:
* en-US
* fr-FR
* ru-RU

**Found a translation error. Help us! Read more here:** [Translating Ariadne](https://github.com/ariadnabot/locales)

**`/configuration excludedhours [event] [hours]`** - Tired of getting useless notifications when you sleep or work? Exclude certain hours, Ariadne won't send you messages within these hours. This can be done for each event independently. **This is a planned feature and not usable right now.**

**`/configuration events [action] [events]`** - Disable certain notifications e.g for Brawls, Portals, etc.


***
### Star Conflict

**`/cargodrones [location]`** - Get the nearest cargo drone for your location.

**`/craft [ship]`** - Get the required resources for crafting a ship

**`/ores [ore]`** - Search a certain ore and get the location of it.

**`/patterns [event]`** - When will certain ingame events start? Use this command and find it out.

**`/shiploot [ship]`** - Star Conflict has a lot of special ship-bound equipment. Find out what it is and where you can find it in open space.

**`/statistics [type] [player]`** -  Get the ingame statistics for a player. This works with the ingame name! 
Types: 
* PVP
* PVE
* FULL (everything: PVP + PVE)
* Image (Image from Shedi's image generator. use with caution)

***

### Utility

**`/help (command)`** - Get all commands or details for a specific command.

**`/info`** - Informations about the Ariadne Bot.

**`/invite`** - Invite the bot to your discord server.

**`ping`** - You should know what this does.

**`/report [actual_behavior] [expected_behavior]`** - Report an error. A quick and dirty implemention only. Please use the [support server](https://discord.gg/QXNDzHCRq8).

***