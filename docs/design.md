# Grip: Game Design Document

This document collects Grip's mechanics as they are described. It records design intent only; anything not yet decided goes under **Open questions** rather than being filled in.

## Overview

Grip is a 4X civilization simulator whose mechanics aim to be hyper-realistic. It deliberately bucks the conventions of the genre, primarily those of Sid Meier's *Civilization* franchise and *Humankind*.

## Mechanics

### Meme Tree

The traditional "tech tree" is replaced with a radial **meme tree**.

A **meme** is a piece of knowledge. It could be as simple as how to build a fire, or as advanced as knitting or rocketry. (Fire is only an illustration of scope; the simulation will not be *that* detailed.)

#### Memes are local, not global

- Instead of technologies being global, abstract knowledge, memes arise in specific settlements and have to spread from there.
- Because memes are localized, another settlement can only benefit from a meme once it has spread there.
- Capturing a settlement therefore gives you more than control over its resources: it also gives you access to its knowledge.

#### How memes arise

Memes do not arrive through a simple choice by the player. Whether a meme arises in a given place depends on factors such as:

- the settlement's environment
- available raw materials
- other existing memes (some memes are prerequisites for others)
- the sorts of economic and cultural activity in the settlement

The speed with which memes arise depends in part on how much leisure time the population has.

#### Political and religious memes

- Some memes represent **political ideals**. Having a government that is in alignment with your population's political ideals decreases dissidence.
- Some memes represent **religious ideas**. Having policies consistent with those religious ideals decreases dissidence.

### Government (Grip)

This may be the most defining mechanic of the entire game, and it is where the name comes from.

Most civilization and grand strategy games treat government as a global parameter that gives a global stat boost or unlocks certain policies, and treat external threats as the main challenge to expansion and survival. In Grip, the biggest challenge is simply **maintaining control over your empire** and getting your populations to do the things you need them to do in order to succeed.

#### Internal threats

- Internal factions are always a threat to your rule. Settlements can splinter off and form their own kingdom, empire, republic, or other polity.
- Even in territory that technically "belongs" to you, bandits, dissidents and independent-minded people can gather and form settlements that you may initially know nothing about.

#### Imperfect obedience and information

- Your population (settlements, armies) does not just do whatever you tell it to do.
- You do not always have perfect, real-time knowledge of what is going on in far-flung or deeply rural regions of your domain.

#### Compliance and dissatisfaction

Political memes and morale determine how compliant a population is with particular decrees and orders you issue, and how dissatisfied those orders make it.

> Example: a population where communist political memes have taken hold and morale is low will comply with almost anything you command, and its dissatisfaction will rise less than the same command issued to a population with republican memes and high morale.

#### Antagonistic memes

Some memes are antagonistic. A meme like "cottage industry" might reach 95% adoption in a settlement, but memes like "collective ownership" and "private property rights" (and other mutually antagonistic memes) compete with each other for adoption in any given settlement.

#### What limits your actions

Your officially adopted form of government, plus the distribution of memes across your domain, plus the satisfaction of your populace, practically limit the kinds of actions you can take and how you can take them.

## Open questions

These are gaps in the current description, listed so they can be decided later. None of them are decisions.

### Meme Tree

- **Spread:** How do memes travel between settlements (trade, migration, proximity, conquest, something else)? How fast, and can a player speed it up, slow it down, or block it?
- **Radial layout:** What do the rings and directions of the radial tree represent (era, category, complexity)?
- **Player agency:** Since players don't pick memes directly, which levers do they have to encourage particular memes (e.g. shaping economic activity, leisure time, resource access)?
- **Leisure time:** How is a population's leisure time determined, and what does it trade off against?
- **Loss:** Can a settlement lose or forget a meme (e.g. through depopulation or destruction)?
- **Capture:** When a settlement is captured, does its knowledge become available to the conqueror's other settlements immediately, or does it still need to spread from there?
- **Dissidence:** What is dissidence, what are its effects, and how do political and religious alignment combine when a population holds conflicting memes? Is it the same thing as the dissatisfaction described under Government?
- **Visibility:** How much does the player know about which memes exist where, including in other civilizations' settlements?

### Government (Grip)

- **Adoption:** Memes have an adoption percentage per settlement. How does adoption grow or shrink, and how do antagonistic memes compete (zero-sum share, suppression, something else)?
- **Splintering:** What triggers a settlement or faction to break away, and can the player see it coming or win it back?
- **Factions:** What is an internal faction (a settlement, a meme group, a class, a leader)? Can factions span multiple settlements?
- **Information:** How does the player learn what's happening in remote regions (reports, delays, agents, roads)? How stale or wrong can that information be?
- **Hidden settlements:** How are bandit and dissident settlements discovered, and what can the player do about them once found?
- **Compliance in practice:** When a population doesn't comply, what happens? Is an order ignored, done partially, delayed, or met with unrest?
- **Morale vs. satisfaction:** How do morale and satisfaction differ, and what raises or lowers each?
- **Government forms:** Which forms of government exist, and how does the officially adopted one interact with the population's political memes?
- **Armies:** Do armies have their own memes, morale and loyalty separate from the settlements they come from?
