IMPORTANT NOTE!
This is for the C# version of Kthura, which has been deprecated, and will be replaced soon (if it hasn't already been replaced by the time you read this). The new engine will get a complete different scripting engine and configuration handler, and then everything below will no longer work.

Be aware of that!

-----

CSpots are not that complex to understand, in principal, but setting them up right can be a chore.

CSpots can be easily set up by creating a list named "CSpots" in the project file (the file suffixed with .Project.GINI).

~~~ini
[List:CSpots]
$SaveSpot
$RecoverySpot
$Bonus
$Enemy
~~~
Just like that. Please note that all CSpots must be prefixed with a "$". This will tell Kthura it's a CSpot. Just creating CSpots isn't that much fun, now is it? CSpots are just pivots after all, so they are completely invisible to the Kthura draw system. Then why did I bother, putting this feature in, in stead of just relying on regular Pivots?

Easy! Just because Kthura itself doesn't do much with them, doesn't mean your game, or even the editor can't work them out! And then we are talking, aren't we.

In the editor you can use Lua in order to script CSpots out, in your own game, you'll need to work out your own ways to do this. Kthura uses Lua for this.

Now I'm not going to explain in this wiki how to program Lua, there are countless tutorials on the ins and outs of Lua (even one from my own hand). What I can tell is to get this to work, you will need to create a script file. You must place this in your project folder (in the same folder where MyProject.Project.GINI lives), and create a "MyProject.Script.lua" file (in which "MyProject" must of course be substituted by the actual name of your project).

Now, it *is* good practice to start by adding an "init" function into your Lua script. Although it can be skipped, but in complex scripts, this is considered "bad practice". When present Kthura will run it after your script file has been loaded. Using an init function is recommendable because... You can then leave variables you need only during the init process out of your global scope which keeps your scripts and memory usage a lot cleaner, plus, that way you can also be sure all other functions are properly defined before the first one is called, saving your from some nasty error messages you don't want.

~~~Lua
function init()
    print("Testing if Lua works in Kthura! Does it?")
end
~~~
If you put that in your Lua script and run the editor with your project and press ctrl-F1, you should see the "Testing if Lua works in Kthura! Does it?" message among the debug messages. That means you set up your base script well. (You can press Escape to get back in the main editor). Any exceptions/errors Lua may throw will also appear on this debug screen.

# Callbacks

Now I guess it goes without saying, but this Lua script will be used on a CallBack basis whenever needed. 
Lua has five callback functions for each CSpot
- Init => Called before placement. If your CSpot requires user input, it can be set up in this function. If no user input is needed, you can ignore this one.
- Create => Called when the object is created. 
- Show => How must the editor show your CSpot in the editor screen
- Retag => What happens if your CSpot get a new tag
- Remove => What happens if your CSpot is removed (this function is called prior to the actual removal)

for the $SaveSpot CSpot that would look like this if all functions are setup (if not setup, Kthura will simply ignore those and use its own basis functions).
~~~Lua
function CSPOT_SaveSpot_Init()
   -- code here
end

function CSPOT_SaveSpot_Create(myobject,qdata)
   -- Questions asked during the 'Create' phase will be stored as a table in qdata.
   -- code here
end

function CSPOT_SaveSpot_Show(myobject)
   -- code here
end

function CSPOT_SaveSpot_Retag(myobject,oldtag,newtag)
   -- code here
end

function CSPOT_Remove(myobject)
   -- code here
end
~~~
The "myobject" parameter will contain the object in question. Further modifications and stuff are allowed. Retag has the extra parameters "oldtag" and "newtag" with them to make sure no confusion may arise. (myobject will already have the new tag). Of course "Init" does not have an object as it's a function called in preparation of creation, so the object in question does not yet exist on the moment it's called. 

# Function reference

These are a list of functions added to Lua in order to communicate with Kthura. I've also added a few functions which are not really set up for Kthura itself, but which can make your life with Lua as bit easier, as Lua DOES lack a few core functions.

### NOTE! This list is not yet complete!

- print
Same as original "print" command, but linked to the Debug Console of the editor.
- os.exit()
Throws an error due to protection reasons. It's not wise to use this command, at all!
- each()
Used in for commands for arrays. It ignores the keys so you can focus on the values only.
~~~Lua
a = {3,4,5,1}
for v in each(a) do print(v) end
-- Outsputs
3
4
5
1
~~~
- spairs()
Same as "pairs", but it will sort all the key values. You can also attach an extra function to it for more advanced sorting.

- GenerateKey(prefix)
This function generates a unique key to use as a tag. Optionally the "prefix" parameter can be set (strings only) in order to create this key. Unique means that (within the current layer) no other object with the same tag exists. (A rebuild of the TagMap will always take place to make sure this is the case. With a faulty TagMap, this function can fail as well).

- EditorBuild()
Returns the date the editor you are using was compiled.

- SelectedLayer()
Returns the name of the currently selected layer. (NO! The Lua API is NOT able to change layers, and for security reasons that's not gonna happen, either)

- Remap()
Remaps Tags, Labels and the BlockMap. Please note, once an object was created, modified or removed the editor does this automatically, but if any even you may need some extra builds, it's possible.

- Marker(radius,x,y)
Draws a marker on the editor screen. Markers are just circles with a kind of cross-hair in the middle. For x and y the current scroll position will be calculated in as the position on the map is taken and not of the screen itself. The radius must be an integer from 4 till 200 dividable by 4. For small spots 8 is recommended. These markers are only for your benefit after all, as the player can't see them (it's an editor script after all).

- Color(r,g,b)
Sets the drawing color. The values of r,g and b must be an integer from 0 till 255.