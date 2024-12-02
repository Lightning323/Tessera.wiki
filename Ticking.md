# This feature has yet to be implemented!


# [Tick – Minecraft Wiki](https://minecraft.fandom.com/wiki/Tick)
On every tick some chunks near the player are ticked. This chunk tick event:
Causes random blocks ticks on each chunk
Natural mob spawning 
Fire can spread or die out
Scheduled ticks (Water / Redstone)
 



# Scheduled tick
( this is how water is propagated and how Redstone actions are performed  )
 
Some blocks can request a tick sometime in the future. These "scheduled ticks" are used for things that have to happen in a predictable pattern—for instance,[ Redstone repeaters](https://minecraft.fandom.com/wiki/Redstone_repeater) schedule a tick to change state. in[ Java Edition](https://minecraft.fandom.com/wiki/Java_Edition),[ water](https://minecraft.fandom.com/wiki/Water) schedules a tick when it needs to move.
 
As a part of a game tick, each block position that has requested a scheduled block tick gets ticked on the specific game tick.
In[ Java Edition](https://minecraft.fandom.com/wiki/Java_Edition), there are two types of scheduled ticks: block ticks and fluid ticks. Block ticks are executed first based on priority, and then based on scheduling order.
In[ Java Edition](https://minecraft.fandom.com/wiki/Java_Edition), the maximum number of scheduled ticks per game tick is 65,536
 
## Pulses
https://minecraft.fandom.com/wiki/Redstone_circuits/Pulse
 
Redstone components that emit a pulse are scheduled to propagate a signal 1 tick into the fiture and after the signal is propagated, depropagate the signal 2 ticks into the future