This page provides responses to commonly asked questions in the live chat of the stream


# What is this bot doing?

the bot is attempting a Shiny Profressor Oak Challenge in Pokemon Crystal. It works similiar to the regular Professor Oak Challenge exept every Pokemon has to be shiny.

# What exactly is the Professor Oak challenge?

1. You must get every single Pokémon before each gym. It's not enough just to get your starter, Pidgey, Rattata, both Nidoran, Caterpie, etc. in Kanto before fighting Brock, for example, but you have to get them to their highest evolution stage possible. In the example I mentioned, that means getting Venusaur/Charizard/Blastoise, Pidgeot, Raticate, Nidorino, Nidorina, Butterfree, and whatever other Pokémon you can get your hands on at that point of time.
2. You are only allowed to use one game copy if it's a game that has an alternate version, and you are not allowed to trade for Pokédex entries, evolutions, or version exclusives.

3. You are not allowed to use glitches or hacking to get more Pokémon or rare candies, all of the grinding has to be done by hand. Any rare candies you get from the ability Pickup or any that you find that are hidden are allowed, however. It is also allowed (and advisable) in eligible games to use the experience share, Poke Amie to get an exp. boost, delay your Pokémon's evolution to get an exp. boost, and/or reset for better rng to help you go faster, whether that be resetting for a low encounter rate or getting more rare candies from Pickup. At the end of the day, most of the progress you will make is how much time you spend grinding encounters!

# Sections

as already mentioned above the game is divided into sections and the bot has to catch every pokemon obtainable in each section before heading on to the next one.

a detailed overview of the sections can be found here: 
https://docs.google.com/spreadsheets/d/12sxpVf-UUiXKwWE58XQEb0qbPFfLzUi3IpwTCqw7g-Y/edit?usp=sharing

# What exactly are DVs and Hidden Power?

Hidden Power is an attack that can vary in power and type, depending on the user's DVs, or Deter Values. DVs are like built-in Pokemon genes - they determine how strong a certain Pokemon can be. Each Pokemon that you fight has a random DV for every stat, ranging from 0 - 15. If the Pokemon has 15 for a DV, then it can have the max possible stat for that specie. Likewise, if it has a DV of 0, then it will have the lowest possible stat.

How Stats Work
Although the base stats in the first two generations have remained the same since their inception and although the maximum stats of an individual Pokemon are similar to those in later generations, the calculations involved are quite different. What we now call IVs are generally referred to in generations I and II as DVs, or diversification values. Similarly, an analog to EVs is used, called stat experience or stat exp., to determine the growth of a Pokemon's stats. Unlike the later generations, however, there is no cap on EVs and no natures to influence a Pokemon's stats.

DVs range from 0 to 15, and stat exp. can reach up to 65535 in all stats of the same Pokemon. These numbers, along with the Pokemon's base stats and level, are used in the following stat formulae:

STAT = int(((BaseStat + DV)*2+StatPoint)*Level/100)+E

where E = Level + 10 for HP
E = 5 for any other stat.

And StatPoint = int((SQRT(StatExp-1)+1)/4)
Hence, the Stat Exp. caps at 65025. Because the amount is rounded down during calculation, only 63002 are necessary.

The Special DV
Although the Special stat in RBY was split into Special Attack and Special Defense in GSC, they still hold a special bond in regards to their DVs. In order to keep reverse compatibility with RBY, Special Attack and Special Defense actually share the same DV. For instance, a flawless Pokemon caught or bred in GSC will remain flawless when it is traded back to RBY.

The HP DV
Not to be outdone, the HP stat undergoes some quirks. In the Pokemon's data structure, only four DVs are stored: Attack, Defense, Speed, and Special. The HP DV is determined by the last bit of each of these four DVs. An odd Attack DV adds 8, Defense adds 4, Speed adds 2, and Special adds 1. For example, a Lugia with the DVs 5 Atk, 15 Def, 13 Spe, and 13 Spc will have the following HP:

Attack = Odd, HP += 8
Defense = Odd, HP += 4
Speed = Odd, HP += 2
Special = Odd, HP += 1
resulting in an HP stat of 15.

On the other hand, a Dragonite with 15 Atk, 3 Def, 10 Spe, and 11 Spc will have 8 + 4 + 0 + 1, or 13 HP.

(source: https://www.smogon.com/ingame/guides/rby_gsc_stats)

further explaination and calculation examples can be found here:
http://www.psypokes.com/gsc/dvguide.php

# What happens when a shiny Pokemon is encountered? 
when a shiny pokemon is encountered the bot stops and sends me a push notification. Since the supply of Pokeballs is limited in section 1 the catching will be manually. In section 2 we can farm unlimited poke$ with wild paras holding [Big Mushroom] (https://bulbapedia.bulbagarden.net/wiki/Big_Mushroom) so automated catching is an option.

# what do all the values in the stream mean?
- Local Time: my local real life time 
- Session Timer: start of the farm session
- Session Encounters: total amount of pokemon encountered in the session time
- Encounters since last shiny: total amount of pokemon encountered since the last shiny pokemon encounter. Also referenced as "Phase"
- Total Encounters: all time total amount of encounters 
- Total Shinies: all time total amount of shiny pokemon encountered (with duplicates)
- Longest Streak: longest encounter streak in the session
- Daytime: current in-game daytime (this is relevant because encounters change depending on the time of the day: morning, day, night)
- Current Encounter: shows the latest pokemon encountered and its stats (Attack, Defense, Speed, Special) aswell as the held item and the encounter 
  streak
- Most Recent Shinies: shows the 3 most recent shiny pokemon encountered and their stats, held item and encounter time

- Current Target: shows the most important current shiny targets (there can be more potentially needed shinies "current target" will just show the most 
  desired ones - for a detailed overview you can check the [live dex](https://shinydexlog.live/) the pokeball to the right of the sprite does indicate if 
  the species was already caught)

- Session DV Records: shows the pokemon with the highest DVs of the current session
- Recent Encounters: a list of recent pokemon encountered
- Current Section Unique Shinies: shows the total number of unique shiny pokemon obtained until the section is complete

# stream !commands

***
- !commands - Will link you to a full list of commands
- !map - Links to a [interactive map](https://simplyblgdev.github.io/Pokemon/Johto)
- !faq - Will link you to this page! Feel free to use this if anyone asks a question answered here
- !github - Links to the [Github repo](https://github.com/w0px/w0p-autocrystal)
- !target - Responds with the current shiny target(s) and encounter rates
- !section guide -  [Phase Guide Spreadsheet](https://docs.google.com/spreadsheets/d/12sxpVf-UUiXKwWE58XQEb0qbPFfLzUi3IpwTCqw7g-Y/edit#gid=0)




