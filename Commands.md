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

## !log <@loser1> <@loser2> <@loser3> - Use this command once you have started a season to record game records into the bot's system. To successfully log matches, **the winner must type the log command and mention the three losers**. Logging matches is an important part of this bot and will allow you to record and review statistics about past games. All users must be **registered, using a deck and a season must be started** to successfully use this command

## !info <MatchID> - Use this function to find information about a match. This information includes: Winnners, Losers, Time the match took place, etc. Find matches with commands such as !recent, !pending or !disputed. Learn more about each of these functions using !help recent, !help pending or !help disputed

## !pending - Use this function to see a list of unconfirmed matches. Matches can be unconfirmed in a few ways. The most common way is users forgetting to confirm or contest match logs. This function will allow you to find a list of all pending matches. Admins can then force these matches into an accepted state using the command !acceptmatch or they can delete them with !deletematch. More information found using !help acceptmatch and !help deletematch

## !disputed

# League Commands

## !register

## !top

# Season Commands

## !seasoninfo

# User Commands

## !profile

## !recent

## !use

# Admin Commands

## !startseason

## !endseason

## !setseasonname

## !setendseason

## !acceptmatch

## !deletematch

## !add

## !removedeck

## !setconfig

## !getconfig