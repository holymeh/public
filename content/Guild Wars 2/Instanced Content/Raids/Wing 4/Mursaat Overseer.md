---
publish: true
created: 2026-12-20T01:40:43.900+11:00
modified: 2026-12-22T18:11:58.043+11:00
---

**Health**: 22,021,440 (30,000,000 Challenge Mode).
**Enrage**: 6 minutes - increases damage dealt by 200%. Unable to Claim back tiles.
**Fixation**: Player with Claim.

**Mechanics**

- Jade Scouts (94,644 health) slowly move across the board from west to east. When they cross onto a friendly tile, they convert it to an orange enemy tile, which does 3,500 true damage per second to players, unaffected by protection. Every 25.5s, one random Jade Scout periodically gains an orange shield that renders it immune to strike damage or application of new conditions. It can be an already dead Scout. When brought to zero health, the Scout is disabled for 30s during which it regenerates its health.
- Promotion - when Jade Scouts reach the eastern edge, they are promoted to Jade Soldiers (250,000 health (475,000 CM). Soldiers pulse aoe damage, poisoned, torment, and slow every 3s. Each Soldier also gives a stack of Empowered to Mursaat Overseer, increasing all damage it deals by 25%, including its passive aura and the energized tiles. Upon dying, they explode for high damage (dodgeable or blockable), and a new Scout spawns 30s later back on the western edge.
- Interacting with the runes on the east side of the arena gives the player a SAK. Once all three are taken, the encounter starts. A player can only have one at a time. A player cedes the SAK by leaving the board or dying.
- Dispel (18s recharge, unlimited range) - removes the orange shield on a Jade Scout or Soldier. Does not require line of sight. Cannot be body blocked. Can be used while channeling other skills without interrupting them. Can be used while downed.
- Claim (8s recharge, 800 range) - retakes an orange enemy tile. Aiming the claim skill close to the edge of a tile may result in failure, not claiming the tile. Mursaat Overseer follows the player with Claim.
- Protect (180s recharge, 800 range) - creates a circular zone (radius 180) for 5s which makes players invulnerable to damage, including from spikes. Jade Soldiers follow the player with Protect.
- When a player dies, their SAK respawns at its initial rune after the maximum recharge of the skill has transpired.
- Chronomancers with Time Marches On are ideal for Claim and Dispel.
- Spikes operate on a 10 second loop, starting at 5:44 on the timer, certain tiles of the floor in a predefined pattern will glow green. After 5 seconds, huge spears will emerge from the tile, defeating anyone on it. Spikes occur in a sequence of arrangements, with every 25% health threshold changing the pattern and resetting the timer.

![[Assets/Pasted image 20261220105046.png]]

**Challenge Mode**

- Mursaat Overseer has 30,000,000 health (36% increase).
- Jade Soldiers have 475,000 health (90% increase).
- Blues - spawn every 30 seconds starting at 5:33 time remaining and will last for 4 seconds. Different per player. Not standing in a blue results in defeat. Cannot be saved by Protect.
- Overlaps - spikes and blues will coincide if the boss reaches a quarter health phase at x:44/x:14 on the timer, causing spikes to occur 10 seconds later, then emerge while players are on blues.
- [Mursaat Overseer CM Blues](https://docs.google.com/spreadsheets/d/1sJyckiLzQUWou4xNlZW3wyN11lTuM0pYjfiPq3GPw8Q/edit?gid=0#gid=0)

![[Assets/Pasted image 20261220113228.png]]
All blues are rotations of this pattern, hence there is always a central and corner blue.

Since spike timings are dependent on when the boss is brought to its quarter-health barriers, there is a non-zero chance that a squad may run into a situation where the positions and timings of the four-second Blue detonation and five-second Spike activation **line up exactly**.

Recognizing when this overlap is going to occur or whether there is enough to to move out of one and into the other is the trickiest part of the Challenge Mode encounter:

- If Blues unambiguously spawn first, they will detonate first and the squad will have enough time to move before the Spikes come up.
- If the Spikes have been charging up for a while before a Blue spawn (greater than 4 seconds), there is likely enough time to wait for them to come up before dodging into the Blues.
- If Blues spawn a little bit after the Spikes start charging up, the player with **Protect** should immediately place it directly in the center of the board.
- Since all four Blue patterns have a tile in the central four, all players in the squad will be able to stack in their Blue without dying to the Spikes.

```
1. Basically, spikes come up every 10 seconds, but that timer restarts when MO starts a new phase
    
2. By hitting the phase at the right moment (with the right DPS value), you get spikes that match. That number is 197k at 50% health, so in P3 you get a spike that matches the blue spawn exactly
    
3. By then dropping your DPS to 194k, P3 takes exactly long enough so the spikes in P4 will again perfectly align with the blue
    
4. Since your DPS is kind of shit, you get 2 blues in P4, and there are no more pattern resets for you either, so both blues are covered by spikes
    
5. Here's another fun fact: Squad DPS between 236k and 258k throughout the fight is completely safe from all kinds of blue/spikes.
```

![[Assets/Pasted image 20260628145503.png]]
Times = when you push into 75/50/25% health of MO
Squad DPS = what squad DPS you need for that
The times I listed are always the bad ones, the one ending in 6 (so 26, 36, 46, 56, ...) is the worst because blue = spikes, if you phase slightly earlier you can technically wait for spike and then go blue, if you phase slightly later you can technically go blue and then dodge out of spike.
If you are actually in the fight, you need to make sure to phase (75/50/25) MO on an enrage timer that ends in 0, 1, 2, 6, 7, 8 or 9.
(also obligatory note: when I talk about squad dps, **I mean total damage divided by fight time**, I do not mean _average DPS in the current phase_ or _DPS of the currently alive DPS players_)
And here's what's actually useful advice in all of this: Watch when the spikes spawn (not when they kill, when they are announced!). If the enrage timer shows X:X4, you are in trouble for the next blue, prepare to protect.
