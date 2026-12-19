# retro rpg remaker

2026-12-19-18-26-25

Open source engine to remake old rpg-like games with the new look

![screenshot](sc.png)


What is it:

If you want to play old rpg-like games from around 1988 onwards with the new look, like 'modern' rpg classics, you've come to the right place.

Goal:

Create modular rpg engine, first with well known rpg-like rules, then add other options, like first person view, blobbers (like strength and spells), cyber rpg, nuclear wasteland, old space rpg for those traveling in space :), saints with swords, etc ...

Make it ai developer friendly. Think everything configurable using (json) config files, even for 'finished', shipped game. Maybe gui editor later.

License: 
- BSD 2 - simple, for the stuff I make.
- OGL for 3.5 SRD rules data.

<hr>

Dev log update:

### 2026-12-19-18-26-25

#### Restart

So, making classic 3.5 rpg like engine, using custom spell names, adding godot gui, and testing it all at once, is too much to cover at once. Who could've guessed :D.

Project restarted on 30.11.2026, with detailed dev map file first. 

Using classic 3.5 SRD OGL rules this time.

And command line gdunit tests, that take much less than 10 minute each :)

- current status: Tier 0 and Tier 1 complete.
- tiers:
  - Tier 0. Foundation (size S, complete 2026-12-10)
  - Tier 1. One creature, one fight (size M, complete 2026-12-18)
  - Tier 2. Tactical combat (size L) - **in development.**
    - Tier 2a. Nonmagical tactical combat
    - Tier 2b. Timed effects and spellcasting
  - Tier 3. Content breadth (size XL, mostly data)
  - Tier 4. Session and game layer (size L)
  - Tier 5. Presentation (size XL)
  - Tier 6. Polish and content (open-ended)

Nothing to show yet on this iteration: mostly working non gui engine features, like rules, importing races, classes, text based tests commands/fights, etc.

If someone wants to buy me an AI sub, let me know ;)

<hr>

### 2026-11-14-11-06-50

progress report:

<!-- Universal RPG Engine - progress.md
last modified (local): 2026-11-14-11-06-50
instructions: on modify, update string.
-->

#### Project progress

Project started (local): 2026-11-02-06-33-00

#### Assessment (local): 2026-11-14-11-06-50

- First playable vertical slice: ~55% complete.
- Full reusable Universal RPG Engine scope: ~30% complete.

| Department | Estimate | Status |
|---|---:|---|
| Foundation / data loading | 90% | Godot structure, JSON data, characters, races, classes, and skills are present. |
| Exploration / maps | 75% | Three connected areas, selection, navigation, and interactions are present. |
| Combat framework | 60% | Turns, grid movement, attacks, reactions, and several actions are present. |
| Character rules | 35% | Core attributes and skills exist; saves, conditions, armor, spells, and progression remain. |
| Quest, save/load, UI | 75% | One working quest, reward, persistence, HUD, and MCP support are present. |
| Content / art | 20% | Functional placeholders exist; coherent low-poly art and more content remain. |
| Modding foundation | 15% | Data-driven pieces exist; schemas, override system, and example ruleset remain. |
| Future engine modes | 0–5% | Blobber, procedural variation, extra rulesets, and RTwP are not started. |

The immediate bottlenecks are the rules layer, content and art pass, and modding architecture.




