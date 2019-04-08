Kthura cannot be compared to any 2D map editor you may have come across (at least, not that I know of).
This of course, since Kthura is object based. Everything is an object. Although Kthura supports using grids, merely to make things easier, Kthura can cheat on that grid, and can go anywhere. Therefore it's important you understand how Kthura handles these.

# Object Types

Object Types, well, I guess the name implies what it means. The kind of objects. By itself Kthura supports the next kinds of object types:

## Tiled Area

An area in which the same texture is repeated as far as the bounderies you set for it reach. They are idea for drawing walls and floors.

## Obstacles

Obstacles are basically objects you just place and are shown once. Like one tree or one lamp post. 

## Zones

Invisible areas. They can be used as markers, or as a place were a story event must start, well, they have many purposes. They are really helpful if you want to prevent your map getting ugly, but the core of Kthura must understand a few things about the map.

## Exits/Pivots/CSpots

These are just invisible spots. You can place them anywhere. I use "Exits" mostly as starting points in my map. The position where the hero must start. The name "Exit" came from that they were originally only meant as "teleport exits", but I later decided that since (especially when writing an RPG) it would all be the same thing. Pivots are the same as "exits" only not really marked as such. 
CSpots (in which the "C" stands for "Customized") are normally pivots, but can also be scripted in the editor to do more with. In my Fairy Tale REVAMPED project I used CSpots, plus scripts for the editor to generate a savespot. 




# Blockmap

The blockmap is a grid based map of where the player can go and not go. The "Impassible" and "ForcePassible" bits are used here. (Please note that if an area is both "Impassible" and "ForcePassible" then the latter will win the "conflict". Always). Most blockmaps are based on a 32x32 grid. This can be altered, but I recommend against that.
The feature was implemented to gain RAM and performance (the tighter the grid the slower and more RAM eating your map becomes).

# Dominance

This is one of the most important fields to understand. Messing up with Dominance will definitely ruin your map. Now the effects are only visual, yet, its importance cannot be underestimated. The Dominance value will determine the overlapping objects. If two objects collide, the one with the highest dominance value will be seen, and the lower dominance will "disappear" behind the object with higher dominance. The tunnel under the river in the "Subterranean River" in TFTREVAMPED was possible by making the dominance of the water and the other objects very very high, so Jake and Marrilona's dominance would be outranked, and thus the illusion could be created they went through a tunnel under the water. 

-- DOCUMENT NOT YET COMPLETE --