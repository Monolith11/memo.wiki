# Damage formula relationship
Condition: Normal Cast / Assist  
Refer to: Alpha / Beta / Current

Code | Skill Name | Condition | Refer to
--- | --- | --- | ---
a13 | Shadow Strike (Projectile) | Normal | Current
a22 | Spin Cutter (Projectile) | Normal | Alpha
a22 | Spin Cutter (Projectile) | Assist | Alpha
a31 | Rolling Curve (Projectile) | Normal | Impossible to check(so Alpha)
a31 | Rolling Curve (Projectile) | Assist | Alpha (and hit twice)
a32 | Rolling Assaulter (Projectile) | Normal | Impossible to check(so Alpha)
a32 | Rolling Assaulter (Projectile) | Assist | Alpha (and hit twice, fires twice)
a41 | Wind Cutter (Tornado) | Normal | Current
a41 | Wind Cutter (Tornado) | Assist | Current
a43 | Storm Break (Tornado) | Normal | Current
a43 | Storm Break (Tornado) | Assist | Current
a43 | Storm Break (Electric Area) | Normal | Current
a43 | Storm Break (Electric Area) | Assist | Current
b12 | Power Stamp (Shockwave) | Normal | Beta
b12 | Power Stamp (Shockwave) | Assist | Beta
b22 | Throwing Weapon | Normal | Current
b22 | Throwing Weapon | Assist | Current
b43 | Earth Break (Electric Area) | Normal | Current
b43 | Earth Break (Electric Area) | Assist | Current
sr | Shadow Rain | Normal | Current
51 | Limit Break | Normal | Current
52 | Joint Attack | Normal | Current
53 | Shadow Flash | Normal | Current
54 | Ego Weapon | Normal | Current

# Assist Delay
Assist's AS is based on their own weapon, but reduced by current character's AS reduce value.  
e.g.  
Alpha's assist AS have 6 - 2(from Beta's sword mastery) - other buffs  
Beta's assist AS have 8 - 3(from Alpha's sword mastery) - other buffs  

Assist delay has additional 60ms to pre delay for every skill cast.  
e.g. b41 b42 b43 will have an additional 180ms delay.  

a11, a12, b11, a21, b21, a31, b31, a41, a42, b41 doesn't apply skipActionFrame.  
On the other hand, skills that has property that called as "isAuto", can apply skipActionFrame as well.  
a32 always have 630(not included +60) delay. (Couldn't find any reason)  
You can cancel b11 after 360ms(not inlucded +60, and AS will apply)

with AS2, if you used a41 a42 a43 as main attack, and b41 b42 b43 as assist, result will be like this.

time | skill | time | skill
--- | --- | --- | ---
0 | a41 | 0 | b41 pre delay
 | | | 60 | b41
420 | a42 | |
 | | | 690 | b42 pre delay
 | | | 750 | b42
900 | a43 | |
 | | | 1110 | b42(Shockwave)
 | | | 1320 | b43 pre delay
 | | | 1380 | b43
1590 | end of a43 | |
 | | | 2070 | b43(Shockwave)
 | | | 2070 | b43(Electric Area)
 | | | 2460 | end of b43

# Assist Time
2.6s Assistable duration  
3.1s cooldown

# Critical Bind / Divine Leer
Critical Bind is not applied if skills used as assist.  
Divine Leer is applied if skills used as assist.

# Delay Cancel
1. Make assist cooldown
1. Use skill
1. After assist cooldown ends, you can cancel delay by using assist

Cancelable skills: Any skill, except for Joint Attack(maybe)

# about cancel with not learned skill
If you don't have cancel destination skill, you can't cancel.  
e.g. If you didn't learned a13, you can't cancel a12.