## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the game is to escape The Lab, so that they cannot enslave you. Use your powers to reverse gravity, phase through objects, and rewind time to navigate through challenging levels and escape the sinister clutches of The Lab.
#### Gameplay Mechanics
In the game you can reverse gravity, phase through objects for a limited amount of time, and rewind time, but you can only go back to a certain point in time. When you rewind time, you have a choice as to whether or not you rewind yourself, as well. You can rewind time and revive yourself within one second of death, if cooldowns permit. Both phasing through objects and rewinding time are tiring, and you must rest before you can use it again (cooldowns).

Obstacles:
* anchored, chained, and non-anchored or chained "touch me you die" blocks

    player interaction: Gravity reversal to avoid
* enemies that shoot bullets with a gun (some don't have guns, some are immune to time reversal and/or gravity reversal)

    player interaction: avoid through phasing or time reversal after a gravity reversal
* walls

    player interaction: phase through
* sliding security doors

    player interaction: reverse time on the door and run through
* areas that restrict abilities

    player interaction: use the non-restricted abilities
* areas that increase/decrease speed

    player interaction: adjust timing
* Areas that slow down time

    player interaction: evaluate the obstacles that are coming, and react
* Levels that can be previewed beforehand

    player interaction: plan out every move according to powers and cooldowns
#### Level Design
All levels are finite runners. Some levels can be previewed in their entirety before playing, and the hero can slow down time in other levels in order to assess, plan moves, and execute those moves. A typical level would last around 1~2 minutes, and there would be numerous obstacles that would require using all 3 powers to pass. Some obstacles will be immune to shifts in gravity and/or time travel, but all can be phased through. This is sort of like geometry dash.

[Back to top ^](#)

---

### Technical

#### Scenes
* Main Menu (After MVP)
* Upgrades screen (After MVP)
* Level Select Screen
* Gameplay Screen
#### Controls/Input
Swipe up to have gravity pull the character up, swipe down to have gravity pull the character down, swipe right to be able to phase through any objects for a limited amount of time, swipe left to rewind time for everything, including the character, tap and hold to rewind time for everything, excluding the character (There is a limit on how far back one can rewind)
#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your game_
* Make Level 1 Scene
* Make GameScene code - all controls with cooldowns
* display cooldowns on-screen
* Make Level 2 chain spikes
#### Week 2
_finishing a playable build_
* Make evil scientists work (1 day)
* Make 5 more levels (1 day)
* Make the tutorial (2 days)
#### Week 3
* Add currency (1 day)
* Implement saving whether or not a level was beaten, and lock/unlock levels accordingly (use plist) (2 days)
* Improve game navigation - navigating through the levels AND make a navigation tutorial/Shop intro (1 day)
* Implement analytics using Fabric Answers and Random treasure chests (1 day)
* Lower base gravity to balance flying mid-air, nerf level 8 by lowering gravity, add level number when playing/previewing level, while previewing, put moving block inside view, arrow on top with direction of movement, add increase/decrease speed sections, and add a shop button and/or back button that leads to the level select screen after beating a level, roll animation when phasing, move resume button with other buttons, stop running in the air/when starting level/when ending level (1 day)

#### Week 4
* Find Art for Hero with animations (1 day)
* Find art for background(s) (1 day)
* Find art for obstacles (1 day)
* Create 10 more levels (2 days)
* Play test

#### Week 5
_starting the polish_
* Play test

#### Week 6
_submitting to the App Store_
* App Name = The Lab-runyth
* App Icon & Description (1 day)
* Screenshots
* Shipping to the App Store

[Back to top ^](#)