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

## Open questions

These are gaps in the current description, listed so they can be decided later. None of them are decisions.

### Meme Tree

- **Spread:** How do memes travel between settlements (trade, migration, proximity, conquest, something else)? How fast, and can a player speed it up, slow it down, or block it?
- **Radial layout:** What do the rings and directions of the radial tree represent (era, category, complexity)?
- **Player agency:** Since players don't pick memes directly, which levers do they have to encourage particular memes (e.g. shaping economic activity, leisure time, resource access)?
- **Leisure time:** How is a population's leisure time determined, and what does it trade off against?
- **Loss:** Can a settlement lose or forget a meme (e.g. through depopulation or destruction)?
- **Capture:** When a settlement is captured, does its knowledge become available to the conqueror's other settlements immediately, or does it still need to spread from there?
- **Dissidence:** What is dissidence, what are its effects, and how do political and religious alignment combine when a population holds conflicting memes?
- **Visibility:** How much does the player know about which memes exist where, including in other civilizations' settlements?
