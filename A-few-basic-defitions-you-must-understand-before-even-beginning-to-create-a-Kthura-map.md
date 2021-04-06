Kthura cannot be compared to any 2D map editor you may have come across (at least, not that I know of).
This of course, since Kthura is object based. Everything is an object. Although Kthura supports using grids, merely to make things easier, Kthura can cheat on that grid, and can go anywhere. Therefore it's important you understand how Kthura handles these.

# Object Types

Object Types, well, I guess the name implies what it means. The kind of objects. By itself Kthura supports the next kinds of object types:

## Tiled Area

An area in which the same texture is repeated as far as the boundaries you set for it reach. They are idea for drawing walls and floors.

## Stretched Area

Similar to a tiled area, with the difference that in a stretched area, the texture is just stretched to fill the entire selected area. Use with care, as ratios between width and length are ignored. It follows the sizes you give, and the texture will be scaled to fit, and that's it.

NOTE: This feature was first implemented in Kthura version 20.07.29 (in the C# edition), so any version or edition predating that (those would be the pure LOVE2D, and the BlitzMax editions) will NOT support this kind of object and likely throw and error if used in game engines using such a version of Kthura. If you are not sure the engine you use supports this feature, better not use it. 
The BlitzMax edition is for now deprecated (unless somebody else wishes to maintain it... let me know, and as well as the LOVE2D version, so those two will likely never be updated).

## Rect

Just a rectangle, which you can color and give an alpha channel in any way you want.

NOTE: This feature was first implemented and made official in Kthura version 21.04.06 - Although the C# libraries should support it, the C# editor does not as this was implemented as the C++ version was already on the way, there it is implemented. The BlitzMax and Lua LOVE versions do not supported (and as both are discontinued, I won't implement it anyway. Anyone who wants to take over those two are welcome to do so, as long as the license rules are upheld).

## Obstacles

Obstacles are basically objects you just place and are shown once. Like one tree or one lamp post. 

## Zones

Invisible areas. They can be used as markers, or as a place were a story event must start, well, they have many purposes. They are really helpful if you want to prevent your map getting ugly, but the core of Kthura must understand a few things about the map.

## Exits/Pivots/CSpots

These are just invisible spots. You can place them anywhere. I use "Exits" mostly as starting points in my map. The position where the hero must start. The name "Exit" came from that they were originally only meant as "teleport exits", but I later decided that since (especially when writing an RPG) it would all be the same thing. Pivots are the same as "exits" only not really marked as such. 
CSpots (in which the "C" stands for "Customized") are normally pivots, but can also be scripted in the editor to do more with. In my Fairy Tale REVAMPED project I used CSpots, plus scripts for the editor to generate a savespot. 

## Actors

These can (for security reasons), but be put in by the editor. They can spawn on all types of exits (preferably exits), and best is to make your game project do that. They use a special extended class to provide more possibilities to work out as a true actor. Can be used to spawn your heroes, and NPCs (although I'd only do that on NPCs that can walk around. For actors who do not move, I'd recommend to use an obstacle in stead).




# Blockmap

The blockmap is a grid based map of where the player can go and not go. The "Impassible" and "ForcePassible" bits are used here. (Please note that if an area is both "Impassible" and "ForcePassible" then the latter will win the "conflict". Always). Most blockmaps are based on a 32x32 grid. This can be altered, but I recommend against that.
The feature was implemented to gain RAM and performance (the tighter the grid the slower and more RAM eating your map becomes).

# Dominance

This is one of the most important fields to understand. Messing up with Dominance will definitely ruin your map. Now the effects are only visual, yet, its importance cannot be underestimated. The Dominance value will determine the overlapping objects. If two objects collide, the one with the highest dominance value will be seen, and the lower dominance will "disappear" behind the object with higher dominance. The tunnel under the river in the "Subterranean River" in TFTREVAMPED was possible by making the dominance of the water and the other objects very very high, so Jake and Marrilona's dominance would be outranked, and thus the illusion could be created they went through a tunnel under the water. 

# Rotten Object

This can happen easily in Kthura. These are objects (mostly Tiled Areas or zones) of which the set data make it impossible to spot or even edit in the editor. The Rotten Object remover tries to spot and remove them. They do take up RAM, and they can even affect the BlockMap with unexpected behavior, and you simply don't want that.

# Tags

Tags are a way to easily spot objects you really want to be spottable. Exit spots, actors, and zones to which game events are tied when the player enters them are really the kind of objects you want to use this for. A wall without more meaning than just being a wall you can't go through, and floor that has no more function than just being a floor should not be tagged. 

Tags must be unique, so no two objects (in the same layer, as cross-layer this is less of a problem. Heck I use the same tag in multiple layers myself all the time) may have the same tag. 

# Labels

Labels are used to group multiple objects together. I used them most of all to make a room only visible when you enter it and to turn it invisible when you leave. In stead of having to hide all objects, labels help me to make Kthura do it by itself. Labels do not have to be unique, and one object can even have multiple labels (separate them by commas in the label string). I do not recommend to use labels to quickly identify objects. I do think tags are the better choice then.

# Layers

I was never happy about this name, but it has stuck to Kthura ever since it was the first word that came to mind, and now it would only work me into bugs if I changed it. Don't confuse layers with the way TeddyBear and other tile based map editors use the term, or how graphic software use the term, as layers in Kthura have nothing to do with that at all (the dominance system makes it unneeded). In Kthura each layer is a complete independent map and all these are just loaded in once. In my RPG games I used the layer function most of all to make dungeons able to feature multiple rooms that could not conflict each other, but having to load each room separately would be impractical as you would have to load each time the player goes back and forth and that gets annoying after awhile. Layers simply speed that process up. Layers all have a unique name and basically you decide if there is an order in which the player passes through them. 

# Rotation

Well, I don't need to explain what rotation is, but I do need to point a few things out about them.
- Only obstacles will rotate. On other kinds of objects this is by default ignored. Tiled objects will never rotate out of technical issues.
- Kthura will only store rotations in degrees in its map files. This has to do with Kthura's history in BlitzMax where rotation features were set in degrees, but I think that purely from a designer's perspective degrees will be better also. It has also to do that degrees are easier to store as ints than radians, and this way I could avoid rounding issues.
  - Files exported to other languages will contain rotation values stored in both radians as degrees. Both numbers should basically represent the same angle. It's the up to you to decide what value suits you best.
  - Although not supported by the editor the Kthura class for C# has "RotationDegrees" and "RotationRadians" as variables, and both variables will always represent the same value. As a matter of fact, if you assign an angle in degrees to RotationDegrees, C# will immediately calculate the same angle in radians and store the outcome in RotationRadians, and vice versa. If your game needs to turn things around, you can decide yourself what you want to use. Since radians are more common in programming languages, you may wanna go for that, but hey, it's your call.

# Origin

This is basically coordinate (0,0). Of course, contrary to a math raster, the higher the y,the lower on the screen.
Kthura has no official maximum of how high coordinates may be. Basic rule is, the higher the highest x and y are, the more ram the blockmap will take up. Kthura has however not able to use negative coordinates in the blockmap routines, meaning that as soon as either x or y is a negative number, the blockmap will always say the area is blocked. 
In Kthura any coordinate where either x=0 or y=0 is considered part of the origin. As soon as either x<0 or y<0 we call that in Kthura an UnderOrigin coordinate. For drawing and stuff, that is all fine, but the entire UnderOrigin area will always count as unreachable areas in the BlockMap and any Impassible or ForcePassible settings will be ignored. In order to help you prevent going "UnderOrigin", the Kthura editor will color the UnderOrigin areas red in the editor field. The Editor won't stop you to put something there though.
Although, I do confess myself guilty, I do consider placing objects UnderOrigin as a kind of a crime, and I do not even advice you to avoid doing it as much as possible, but actually not to do it at all.

-- DOCUMENT NOT YET COMPLETE --