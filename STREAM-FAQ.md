This page provides responses to commonly asked questions in the live chat of the stream


# What is this bot doing?

The bot is attempting a Shiny Profressor Oak Challenge in Pokemon Crystal. It works similiar to the regular Professor Oak Challenge exept every Pokemon has to be shiny.

# What is a shiny Pokémon?

Shiny Pokémon are rare variants of Pokémon that are differently colored than other Pokémon of their species.

In the generation 1 and 2 games, four numbers are rolled from 0-15: the Attack DV, Defense DV, Speed DV, and Special DV. These numbers factor into how the stats of a Pokémon are calculated.


(side note: HP has its own Determinate Value, but it is not rolled.
It is instead calculated using the other four DV’s. Thus, the HP DV
is not relevant.)

Shininess is determined by DV's. In order for a Pokémon to be shiny, the following requirements must be met:
The Defense DV must be `10`.
The Speed DV must be `10`.
The Special DV must be `10`.
The Attack DV must be `2, 3, 6, 7, 10, 11, 14, or 15`.

This sounds oddly specific at first, but these numbers all have a third bit of 1 when put into binary.
e.g. `2 is 0010, 7 is 0111, 15 is 1111`, so they’re included, but `5 is 0101`, so it is not included.

The chance of rolling a DV of exactly `10 is 1/16`, and the chance of rolling a valid attack DV is `8/16`.

or `1/8192` when simplified.

![](https://daily.pokecommunity.com/wp-content/uploads/2017/09/119-Shiny.gif)

![shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal_shiny/ani_c-S_006.gif)
![non shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal/ani_c_006.gif)
![shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal_shiny/ani_c-S_009.gif)
![non shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal/ani_c_009.gif)
![shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal_shiny/ani_c-S_003.gif)
![non shiny](https://www.pokencyclopedia.info/sprites/gen2/ani_crystal/ani_c_003.gif)

# What exactly is the Professor Oak challenge?

1. You must catch every obtainable Pokémon before each gym. On top of that you have to fully evolve the Pokémon before heading to the gym leader. 

2. You are only allowed to use one game copy if it's a game that has an alternate version, and you are not allowed to trade for Pokédex entries, evolutions, or version exclusives.

3. You are not allowed to use glitches or hacking to get more Pokémon or rare candies, all of the grinding has to be done by hand. Any rare candies you get from the ability Pickup or any that you find that are hidden are allowed, however. It is also allowed (and advisable) in eligible games to use the experience share, Poke Amie to get an exp. boost, delay your Pokémon's evolution to get an exp. boost, and/or reset for better rng to help you go faster, whether that be resetting for a low encounter rate or getting more rare candies from Pickup. At the end of the day, most of the progress you will make is how much time you spend grinding encounters!

# Sections

As already mentioned above the game is divided into sections and the bot has to catch every pokemon obtainable in each section before heading on to the next one.

[a detailed overview of the sections can be found here](https://docs.google.com/spreadsheets/d/12sxpVf-UUiXKwWE58XQEb0qbPFfLzUi3IpwTCqw7g-Y/edit?usp=sharing)

# Does the bot read the game memory?

Yes, the bot reads certain areas of the memory and RAM values. This is used, among other things, to read out stats, held items and the location.

# What exactly are DVs and Stats?

Although the base stats in the first two generations have remained the same since their inception and although the maximum stats of an individual Pokemon are similar to those in later generations, the calculations involved are quite different. What we now call IVs are generally referred to in generations I and II as DVs, or diversification values. Similarly, an analog to EVs is used, called stat experience or stat exp., to determine the growth of a Pokemon's stats. Unlike the later generations, however, there is no cap on EVs and no natures to influence a Pokemon's stats.

DVs range from 0 to 15, and stat exp. can reach up to 65535 in all stats of the same Pokemon. 

The Special DV
Although the Special stat in RBY was split into Special Attack and Special Defense in GSC, they still hold a special bond in regards to their DVs. In order to keep reverse compatibility with RBY, Special Attack and Special Defense actually share the same DV. For instance, a flawless Pokemon caught or bred in GSC will remain flawless when it is traded back to RBY.

The HP DV
Not to be outdone, the HP stat undergoes some quirks. In the Pokemon's data structure, only four DVs are stored: Attack, Defense, Speed, and Special. The HP DV is determined by the last bit of each of these four DVs. An odd Attack DV adds 8, Defense adds 4, Speed adds 2, and Special adds 1. For example, a Lugia with the DVs 5 Atk, 15 Def, 13 Spe, and 13 Spc will have the following HP:

`Attack = Odd, HP += 8`
`Defense = Odd, HP += 4`
`Speed = Odd, HP += 2`
`Special = Odd, HP += 1`
`resulting in an HP stat of 15.`

On the other hand, a Dragonite with 15 Atk, 3 Def, 10 Spe, and 11 Spc will have 8 + 4 + 0 + 1, or 13 HP.

[source](https://www.smogon.com/ingame/guides/rby_gsc_stats)
[further explaination and calculation examples](http://www.psypokes.com/gsc/dvguide.php)

# What happens when a shiny Pokemon is encountered? 
When a shiny pokemon is encountered the bot stops and sends me a push notification. Since the supply of Pokeballs is limited in section 1 the catching will be manually. In section 2 we can farm unlimited poke$ with wild paras holding [Big Mushroom](https://bulbapedia.bulbagarden.net/wiki/Big_Mushroom) so automated catching is an option.

# What do all the values in the stream mean?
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

# Are the shiny odds manipulated?
No, we are using a vanilla version of US Crystal nothing is manipulated.
# Stream !commands

***
- !commands - Will link you to a full list of commands
- !map - Links to a [interactive map](https://simplyblgdev.github.io/Pokemon/Johto)
- !faq - Will link you to this page! Feel free to use this if anyone asks a question answered here
- !github - Links to the [Github repo](https://github.com/w0px/w0p-autocrystal)
- !target - Responds with the current shiny target(s) and encounter rates
- !sections -  [Section Guide Spreadsheet](https://docs.google.com/spreadsheets/d/12sxpVf-UUiXKwWE58XQEb0qbPFfLzUi3IpwTCqw7g-Y/edit#gid=0)

# Unown Letter generation and why I and V are the only shiny letters

As some of you probably know, only certain letters can be shiny, and that’s because Unown forms are ALSO generated using a Pokemon’s DV's. This can affect the probability, but by how much?

_To be specific, only the letters I and V can be shiny. Why is that? Let’s talk about how Unown letters are actually generated using the DV's._


Let’s say, for example, that the game rolls an Unown with a 5 Attack DV, a 12 Defense DV, a 10 Speed DV, and a 15 Special DV.

First let’s write out the DV's in order:
`5 12 10 15`

Now, let’s put them in binary:
`0101 1100 1010 1111`

At this point, the game takes the two middle bits of each number and turns them into a single 8-bit number:

`0101 1100 1010 1111  ———> 10100111`

Now let’s convert this magic number back into decimal. We should get a number between 0 and 255:

`10100111 = 128+32+4+2+1 = 167`


Alright, so admittedly, this next part is pretty clever. The game uses this magic number to determine the Unown letter through the following table:
`A: 0-9`
`B: 10-19`
`C: 20-29`
`D: 30-39`
`E: 40-49`
`F: 50-59`
`G: 60-69`
`H: 70-79`
`I: 80-89`
`J: 90-99`
`K: 100-109`
`L: 110-119`
`M: 120-129`
`N: 130-139`
`O: 140-149`
`P: 150-159`
`Q: 160-169`
`R: 170-179`
`S: 180-189`
`T: 190-199`
`U: 200-209`
`V: 210-219`
`W: 220-229`
`X: 230-239`
`Y: 240-249`
`Z: 250-255 (yes, this means Z is less common than other letters)`


_Therefore, our mystery Unown with the DV's of 5, 12, 10, 15 will be a Q. How quaint._

So… where do I and V come into the picture?
Well, remember: Out of the 65536 possible arrangements of DV's, only 8 of them produce a shiny. 
Let’s run this process again with each of these DV sets and see what letters we get:

`DV's: 2 10 10 10`
`Binary: 0010 1010 1010 1010`
`Middle bits: 01010101`
`Magic #: 85`
`Unown Letter I`

`DV's: 3 10 10 10`
`Binary: 0011 1010 1010 1010`
`Middle bits: 01010101`
`Magic #: 85`
`Unown Letter I`

`DV's: 6 10 10 10`
`Binary: 0110 1010 1010 1010`
`Middle bits: 11010101`
`Magic #: 213`
`Unown Letter V`

`DV's: 7 10 10 10`
`Binary: 0111 1010 1010 1010`
`Middle bits: 11010101`
`Magic #: 213`
`Unown Letter V`
`DV's: 10 10 10 10`
`Binary: 1010 1010 1010 1010`
`Middle bits: 01010101`
`Magic #: 85`
`Unown Letter I`

`DV's: 11 10 10 10`
`Binary: 1011 1010 1010 1010`
`Middle bits: 01010101`
`Magic #: 85`
`Unown Letter I`

`DV's: 14 10 10 10`
`Binary: 1110 1010 1010 1010`
`Middle bits: 11010101`
`Magic #: 213`
`Unown Letter V`

`DV's: 15 10 10 10`
`Binary: 1111 1010 1010 1010`
`Middle bits: 11010101`
`Magic #: 213`
`Unown Letter V`


Therefore, only the letters I and V can be shiny.


## Finding the actual probability of encountering a shiny Unown

Ok, but there are still 8 out of 65536 DV arrangements that work, right? Why is it not 1/8192? 
Well… unfortunately, that’s because the bot can only find the letters A-K right now because it doesn’t have the necessary badges to reach the other puzzles.

When generating an Unown, the game rolls the DV's, checks the letter, and makes sure that it’s a letter you’ve unlocked. If it’s not a letter that you’ve unlocked, the game re-rolls the DV's until you get a letter that you’ve unlocked.
In other words, since the bot cannot find the letter V, there are only 4 possible DV arrangements that produce a shiny Unown, and they all produce the letter I.

### Ok, but 4 out of how many? How many possible DV arrangements give the letters A-K?

***

Believe it or not, each of the 256 magic numbers has exactly 256 corresponding DV arrangements, and it IS uniformly distributed.

So, since there are 110 magic numbers that produce a letter A-K (0-109), the total number of DV arrangements that produce a letter A-K is 110 x 256 = 28160. The other 37376 produce a letter that the game hasn’t unlocked yet and will be immediately rerolled.
Conclusion

There are only 4 possible DV arrangements that produce a shiny Unown, and they all produce the letter I.
Since the player can only encounter Unown with the letters A-K, there are 28,160 possible DV arrangements that will not get rerolled.
The probability as a fraction is therefore 4/28160, or 1/7040 when simplified.
In conclusion, the chance of the bot finding a shiny Unown is 1/7040, which is better than normal odds.

credit: CosmicAngel233
