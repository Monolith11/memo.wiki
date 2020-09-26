# Spiral of Mana
Spiral of Mana is not affected by attack speed.  
You can pre-input Spiral of Mana while using either Circle of Mana 1 or Circle of Mana 2 but takes 270ms to cancel.

With AS2:

time | skill
--- | ---
0 | Circle of Mana 1
270 | Spiral of Mana

or

time | skill
--- | ---
0 | Circle of Mana 1
180 | Circle of Mana 2
450 | Spiral of Mana

# Swift of Wind
If hit single target, all attacks receive final damage penalty.

# Breath - Return
Descrition says it's Fusion Skill but doesn't create magic debris.

# Delay
Some Mir skills are controlled by **common.variableReact**.  
**common.variableReact.delay** is used for damage appear timing and received +30ms.  
All ticks are used to hit -> delay.  
But some timing does not deal damage.  

This list is showing common.variableReact.x.delay+30. **(x)** means no damage on that tick.
Skill | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
Dragon Swift | 570 | 570 | 570 | 600 | 570 | 600
Swift of Wind | none
Swift of Thunder | (x)510 | 390 | 390 | 390 | 390 | 390
Dragon Dive | (x)150 | 510 | 390 | 390 | 390 | 390 | 390 | 390 | 390 | 390
Dive of Thunder | none
Dive of Earth | 990 | 480 | 480 | 480
Dragon Breath | 390 | 390 | 390 | 390 | 390 | 390 | 390 | 390
Breath of Wind | 390 | 390 | 390 | 390 | 390 | 390 | 390 | 390
Breath of Earth | none
Dragon Break | 210 | 300 | 300 | 480 | 390 | 390
Imperial Breath | none

Swift of Wind, Dive of Thunder, Breath of Earth and Imperial Breath is using normal formula like `rounddown(time/attack interval + 1)`.  
For Breath of Earth, it's required to wait for 360ms before first hit, so formula will be  `rounddown((time-360)/attack interval + 1)`.  
For Imperial Breath, it's required to wait for 820ms before first hit, but it doesn't corrupt base duration, so formula will be  `rounddown(time/attack interval + 1)`.  

This list is showing that which skill is efficient to cancel remaining delay with Return.
Skill | Base delay | Last Tick Timing | Cancelable Delay
--- | --- | --- | ---
Dragon Swift | 3510 | 2910 | 600
Swift of Wind | 3600 | 3570 | 30
Swift of Thunder | 3360 | 2070 | 1290
Dragon Dive | 3690 | 3390 | 300
Dive of Thunder | 3420 | 2880 | 540
Dive of Earth | 3000 | 1950 | 1050
Dragon Breath | 2910 | 2730 | 180
Breath of Wind | 3330 | 2730 | 600
Breath of Earth | 3420 | 3060 | 360
Dragon Break | 2580 | 1680 | 900
Imperial Breath | 5810 | 4660 | 1150