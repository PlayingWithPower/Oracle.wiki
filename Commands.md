Here is a master list of all commands and their usage.

# Deck Commands
## !decks [args]
Use this function to list all decks on this server. This command will organize by color and then alphabetize all decks. You can also search by 1, 2, 3 or 4-color pairings. Lastly, you can search the list of decks by commander.

### Usage

`!decks` - Returns all decks via a Direct Message (DM). 

`!decks color` - Returns all decks of a single color.  

`!decks guild` - returns all decks of a single guild.

`!decks shard/wedge` - returns all decks of a single shard or wedge.

`!decks 4-color` - returns all decks of the specified for color pairing.

`!decks commander name` - returns all decks using an individual commander name.  Partial/fuzzy names accepted (ex: thrasios, tymna/kraum)

### Arguments
* **Colors**
    * White
    * Blue
    * Black
    * Red
    * Green
* **Guilds**
    * Azorius
    * Dimir
    * Rakdos
    * Gruul
    * Selesnya
    * Orzhov
    * Izzet
    * Golgari
    * Boros
    * Simic
* **Shards/Wedges**
    * Bant
    * Esper
    * Grixis
    * Jund
    * Naya
    * Abzan
    * Jeskai
    * Sultai
    * Mardu
    * Temur
* **4-Color**
    * sanswhite
    * sansblue
    * sansblack
    * sansred
    * sansgreen

## !deckstats [args] | [Season Name/all]
Find information about a decks statistics on this server. Add the 'all' modifier to any query to find information across all seasons. This returns deck statistics about decks and users across specific seasons or all seasons.  
### Usage
`!deckstats` Displays all deck information against the current season.  Decks on this list are displayed via the !setconfig deck threshold.  

`!deckstats <DeckName>` - Displays statistics for a given deck for the current season. 

`!deckstats <DeckName> | <Season Name>` - Displays statistics for a given deck for a given season.  Season names are case sensitive. 

`!deckstats <DeckName> | all` - Displays statistics for a given deck across all seasons in the server.  

`!deckstats @Username` - Displays deck statistics for a given user in the current season. 

`!deckstats @Username | <Season Name>` - Displays deck statistics for a given user for a given season.

`!deckstats @Username | all` - Displays deck statistics for a given user across all seasons in the server.  

## !deckinfo [Deck Name]
Displays information about a specific deck. Examples of information include: Deck Name, Commander, Color Identity, Author(s), Description, Deck List, Discord Link, Deck Type, and Primer Info. 

### Usage
`!deckinfo <Deck Name>` - Returns information for a given deck name.  

# Game Commands

## !log [Player1] [Player2] [Player3]
Use this command once you have started a season to record game records into the bot's system. To successfully log matches, **the winner must type the log command and mention the three losers**. Logging matches is an important part of this bot and will allow you to record and review statistics about past games. All users must be **registered, using a deck and a season must be started** to successfully use this command

### Usage
` !log <@loser1> <@loser2> <@loser3>` - Logs yourself as the winner with 3 losers (@-ing each player on discord)

## !info
Use this function to find information about a match. This information includes: Winners, Losers, Time the match took place, etc. Find matches with commands such as !recent, !pending or !disputed. Learn more about each of these functions using !help recent, !help pending or !help disputed

### Usage
`!info <Match ID>` - Displays information about a specific match.

## !pending
Use this function to see a list of unconfirmed matches. Matches can be unconfirmed in a few ways. The most common way is users forgetting to confirm or contest match logs. This function will allow you to find a list of all pending matches. Admins can then force these matches into an accepted state using the command !acceptmatch or they can delete them with !deletematch. More information found using !help acceptmatch and !help deletematch

### Usage
`!pending` - Lists all pending matches

## !disputed
Use this function to see a list of disputed matches. Matches are disputed when any user contests a match log (downvotes their confirm message). This command is to see a list of these disputed matches, and then force accept or force delete the with the !acceptmatch or !deletematch commands. More information found using !help acceptmatch and !help deletematch

### Usage
`!disputed` - Lists all disputed matches

# League Commands

## !register
Use this function to register yourself for this server's league. Registering is a key step to accessing other portions of the bot. By registering your: matches will be logged, stats will be tracked, other users will be able to look you up and much more

### Usage
`!register` - Registers a user for their servers league

## !top
Use this function to see the top players on the leaderboard for this server's current season. Players are assigned a point based value based on their number of wins and losses. A win gains you X points, while a loss loses you Y points. The system accounts for an average of 25% winrate. You can also search for top by season! Adding the name of a season after !top gives you results from the past. The default number of games to appear on this list is 10 games. Admins are able to configure this value using !setconfig. Find more information about configurations with !help setconfig

### Usage
`!top` - Displays the top X players in each season.

# Season Commands

## !seasoninfo
Use this function to see information about the specified season. This command defaults to the current season when provided no arguments. Information provided includes: Season Name, Season Start Date, Season End Date, etc

### Usage
`!seasoninfo` - Gives seasonal information about the current season
`!seasoninfo <Season Name>` - Gives seasonal information about the specified season. **Case Sensitive**

# User Commands

## !profile
Use this function to see information about a user's statistics on the server. These statistics include: Current Deck, Rating, Favorite Deck, Winrate and specific Deck Stats breakdown. This function defaults to the user typing the command, but can lookup other users

### Usage
`!profile` - Gives information about your profile
`!profile <@User>` - Gives information about a specific user

## !recent
Use this function to see a list of recent matches. This command can look up by: user or season and can be modified with the key-words: 'Server' or 'More'. Typing 'Server' will provide recent matches on this server. Typing 'More' will increase the limit of returned matches

### Usage
`!recent` - Provides information about your recent matches (defaults to most recent 5)

`!recent more` - Provides information about your recent matches (increases the limit of returned matches)

`!recent <@User>` - Provides information about a users most recent matches (defaults to most recent 5)

`!recent <@User> more` - Provides information about your recent matches (increases the limit of returned matches)

`!recent server` - Provides information about the server's recent matches (defaults to most recent 5)

`!recent server more` - Provides information about the server's recent matches (increases the limit of returned matches)


## !use [Deck Name]
Use this function to set your current deck. Before using this command, make sure to type !register to register yourself for your server's league. This command will set your current deck until you change it. After setting your deck, you are able to log matches with other users. This command will check your server's list of usable decks, type !decks to see this list. If you wish to use a deck outside of this list, please use the 'Rogue' modifier to your command. Adding 'Rogue' to your !use command will let us know that you're using a list that isn't on your server's list of decks. You can log any deck with this modifier, and the bot will track your stats for each deck used with the 'Rogue' modifier

### Usage
`!use <Deck Name within your Server's List of Decks>` - Sets your deck to one of your server's predefined decks. An initial list is provided to each server, but this can be curated

`!use <Any Deck Name> | Rogue` - Sets your deck to **any deck**. This is useful for users with homebrews, "non-meta" brews, etc. This allows users to track their "off-meta" decks and have flexibility in their deck choices

# Admin Commands

## !startseason
Use this function to start a new season for this server. This is an Admin-Only command. When you start a season, the bot will automatically name the season a numerical value and assign indefinite end date. When you start a season, users will be able to log matches, check their stats across decks and games, and much more. Seasons can be renamed and configured using a variety of commands including: !setseasonname, !setendseason, !endseason and !seasoninfo. Starting a season is one of the first steps to setting up this bot for your server

### Usage
`!startseason` - Begins a new season in your server. A default name is provided

## !endseason
Use this function to end a season. This is an Admin-Only command. When a season ends: leaderboards are reset, player's personal ratings are reset and rewards are distributed. This command will also tell you of any pending matches remaining in the current season. Ending a season is **final** and cannot be un-done

### Usage
`!endseason` - Ends the current season for a server

## !setseasonname
Use this function to set the name of a season. This is an Admin-Only command that can be changed as many times as you want and as frequently as you want

### Usage
`!setseasonname` <Season Name> - Provides information about your recent matches (defaults to most recent 5)

## !setendseason
Use this function to set an automatic end date to a season. This is an Admin-Only command. Similar to the !endseason function, you will provide this function a date at which you want the current season to end and it will end it automatically for you at the specified date. See !help endseason for more information on what ending a season does

### Usage
`!setendseason <MM/DD/YYYY>` - Sets a predetermined end date for the current season

## !acceptmatch
Use this function to force accept a match. This is an Admin-Only command that should be used in conjunction with !pending or !disputed. Use this function to accept matches that are in a pending or disputed state. This will force the matches to be recognized and counted towards deckstats, ratings, and other aspects of the bot. Use !pending to find a list of matches that haven't been accepted. Use !disputed to find a list of matches that have been disputed

### Usage
`!acceptmatch <Match ID>` - Forces a match into the "accepted" state, awarding points accordingly 

## !deletematch
Use this function to force delete a match. This is an Admin-Only command that should be used in conjunction with !pending or !disputed and should be used with discretion. Admins should use this command when they feel a game was wrongfully submitted. This can be for a variety of reasons including: players disputing matches, cheating, or many other reasons.
Use !pending to find a list of matches that haven't been accepted. Use !disputed to find a list of matches that have been disputed

### Usage
`!deletematch <Match ID>` - Deletes a specific match from the log. These can be disputed, pending or accepted matches. Removes points accordingly

## !add
Use this function to add a new deck to your server's list of decks. This is an Admin-Only command that will allow users to have more options when setting their deck. This function is meant to make this bot adaptive for all servers and metas. An initial seed of decks is provided to each server and will be curated in conjunction to the CEDH Database. Add as many or as few decks as you want. We recommend adding a deck to your server once more than a few people play it. Users can track stats on their custom lists with the !use <Deck Name> | Rogue functionality, so it is not necessary to add every deck users play

### Usage
`!add Deck Alias | Commander | Color | Deck Link | Author | Deck Description | Deck Type | Has Primer? (Yes/No) | Discord Link ` - Adds a deck to your server. Provides you feedback on portions that are incorrect or typed incorrectly

## !removedeck
Use this function to remove a deck from your server's list of decks.  This will remove the list, but will not remove stats about this deck from your server. This is an Admin-Only command to remove old and outdecked deck. Or ones that are simply not used on your server. Curating your decklist is entirely optional

### Usage
`!removedeck <Deck Name>` - Removes a deck from your server's list of decks

## !setconfig
Use this function to set the configurations for your server. This is an Admin-Only command. Default configurations for your server are provided without the need for this command. This command will let you fine tune this experience in a variety of categories. These categories are:
    'Minimum Games' - The minimum number of games before a player shows up in !top

    'Minimum Decks' - The minimum number of games before a deck shows up in !deckstats

    'Leaderboard Length' - The number of players that show up on the leaderboard (!top)

    'Points Gained' - The number of points gained per win

    'Points Lost' - The number of points lost per lose

### Usage
`!setconfig <Config Type> | <New Value> ` - Redefines a configuration for a server. Lets users customize and cater their experience with Oracle

## !getconfig
Use this function to get the current configurations for your server. This is an Admin-Only command and should be used in conjunction with !setconfig. This function should be used to check your current configurations for your server. To see more information about what configurations there are and their users, type !help setconfig

### Usage
`!getconfig` - Provides you information about your server's configurations

## !admin
Use this function to tell Oracle who has admin privileges. This is an Admin-Only command that should be used to allow users with certain @Discord Roles to access Admin-Only functions. This command has two modes: 'add' & 'remove'. 'Add' will add to your server's list of admin roles while 'Remove' will remove from your server's list of admin roles. Both accept multiple inputs, as is highlighted below

### Usage
`!admin add <@Discord Role> <@Discord Role> <@Discord Role>` - Adds Discord Roles to Oracle's list of admin level roles. Multiple roles can be added at once

`!admin remove <@Discord Role> <@Discord Role>` - Removes Discord Roles on Oracle's list of admin level roles. Multiple roles can be removed at once