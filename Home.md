# Table of Contents

- [Rand(osu!)](#rand-osu--)
- [How to use](#how-to-use)
- [How to use like a *GAMER*](#how-to-use-like-a--gamer-)
- [Arguments](#arguments)
  * [Seed](#seed)
  * [osu!standard & osu!catch](#osu-standard---osu-catch)
    + [True Random](#true-random)
    + [Min Scale Factor & Max Scale Factor](#min-scale-factor---max-scale-factor)
    + [Chance of Red Anchors](#chance-of-red-anchors)
  * [osu!taiko](#osu-taiko)
    + [Proportion of Switching Colors](#proportion-of-switching-colors)
  * [osu!mania](#osu-mania)
    + [Scatter](#scatter)
    + [Proportion of Switching Columns](#proportion-of-switching-columns)
- [Result File Names / Difficulty Names](#result-file-names---difficulty-names)
  * [osu!standard & osu!catch](#osu-standard---osu-catch-1)
    + [True Random Off](#true-random-off)
    + [True Random On](#true-random-on)
  * [osu!taiko](#osu-taiko-1)
  * [osu!mania](#osu-mania-1)
    + [Scatter Off](#scatter-off)
    + [Scatter On](#scatter-on)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# Rand(osu!)

Rand(osu!) is a Python3 program that randomizes patterns in any maps in any gamemodes.

# How to use

Drag an .osu file into randosu.py / randosu.exe and follow the instructions.\
Like this:\
![Yeet](https://cdn.discordapp.com/attachments/163634681500270593/642064497707581461/unknown.png)

# How to use like a *GAMER*

1. **osu!taiko Mirror Mod**\
Set *Proportion of Switching Colors* to **100%** and you'll have a "Mirror" mode in Taiko.

2. **I Despise Jacks in osu!mania**\
**Enable** *Scatter* and set *Chance of Switching Columns* to **0%** to keep the original pattern AND replace as many jacks as possible.

3. **I want a minijack challenge in osu!mania**\
**Disable** *Scatter* and adjust *Proportion of Switching Columns* like below:

- **Easy**: 5~10%
- **Normal**: 10~20%
- **Hard**: 20~35%
- **Insane**: 35~55%
- **Torture**: 55~100%

4. **Auto-map**\
Place notes randomly on the screen but on the beat, and then run this program! :D

# Arguments

## Seed

- *Default: Current Timestamp*
- Seed is used to initialize a random number generator. That means the same seed will create the same .osu file if used with the same arguments.
- If left blank, Rand(osu!) will use the current timestamp (current time in seconds counting from 1970-01-01 00:00:00) as the seed.

## osu!standard & osu!catch

### True Random

- *Recommended: Off*
- Rand(osu!) uses original map as a reference so that it won't create an absolute mess. Details are written below.
- This option will ignore all that and create a truly chaotic masterpiece.

### Min Scale Factor & Max Scale Factor

- *Default: 0.8x ~ 1.5x*
- Rand(osu!) calculates the distance between the objects as a reference, multiplies a random number to it, and then use the result to place the next object.
- These arguments will specify the random number's range.

### Chance of Red Anchors

- *Default: 25%*
- Rand(osu!) will first read all the slider curve points as normal anchors. It will then change some of the points to a red one, which will add to the chaos.
- This argument specifies the chance of changing a curve point into a red one.

## osu!taiko

### Proportion of Switching Colors

- *Default: 50%*
- Rand(osu!) will keep the size of all notes and only change the color of some.
- This argument controls the proportion of notes to change.
- In official taiko games, the proportions are:
  * Abekobe(あべこべ): 100% - *Mirror*
  * Detarame(でたらめ): 50% - *Random*
  * Kimagure(きまぐれ): 20% - *Semi-random*

## osu!mania

### Scatter

- *Recommended: On*
- In Lunatic Rave 2, there's a special option called Scatter, which is just like S-Random, except it avoids jacks at all costs.
- This works the exact same in Rand(osu!). It will avoid the stupid jacks anywhere possible.
- Bare in mind that all the arcade games supporting S-Random does not support this.

### Proportion of Switching Columns

- *Default: 100%*
- Rand(osu!) will displace notes to other available columns.
- This argument specifies the proportion of changing the column of a given note.

# Result File Names / Difficulty Names

Randomized .osu files will be created right where your original .osu file is. Here's what the names of the generated files mean.

## osu!standard & osu!catch

### True Random Off

- Difficulty name: Randomized(*Min Scale Factor*~*Max Scale Factor*, Red:*Chance of Red Anchors*)\_*Seed*_*Original Difficulty Name*
- File name: rand(*Min Scale Factor*~*Max Scale Factor*,*Chance of Red Anchors*)\_*Seed*_*Original Difficulty Name*.osu

### True Random On

- Difficulty name: TrueRandomized(Red:*Chance of Red Anchors*)\_*Seed*_*Original Difficulty Name*
- File name: truerand(*Chance of Red Anchors*)\_*Seed*_*Original Difficulty Name*.osu

## osu!taiko

- Difficulty name: Randomized(*Chance of Switching Colors*%)\_*Seed*_*Original Difficulty Name*
- File name: rand(*Chance of Switching Colors*)\_*Seed*_*Original Difficulty Name*.osu

## osu!mania

### Scatter Off

- Difficulty name: Randomized(*Chance of Switching Columns*%)\_*Seed*_*Original Difficulty Name*
- File name: rand(*Chance of Switching Columns*)\_*Seed*_*Original Difficulty Name*.osu

### Scatter On

- Difficulty name: Scattered(*Chance of Switching Columns*%)\_*Seed*_*Original Difficulty Name*
- File name: scat(*Chance of Switching Columns*)\_*Seed*_*Original Difficulty Name*.osu
