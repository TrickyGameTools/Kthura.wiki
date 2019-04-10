That depends on what you need at the present time.

In order to increase performance when Kthura is in full action, Kthura maps maps and indexes of everything. There are basically just lists and dictionaries full with pointers to Kthura's objects, and nothing more. Using these however will make Kthura a lot faster, as it doesn't need to index real-time anymore at every frame drawn, or whenever you need to check a certain object, and blah-blah-blah. Kthura would be awfully slow without doing these indexations.

This of course, also means that changes to your map while in place, do not directly take effect, unless Kthura re-indexes and rebuilds all those things again, after that. And that is where the question about Kthura.automap comes into play. When Kthura.automap is set to true, Kthura will rebuild these maps whenever a value you changed requires it to do so. It will not do all the remaps, only the maps that were needed. However, when you changed over 500 objects during the time of one frame that will need 500 remappings of which only the final one produced the data that will actually be used. Now that would kill the performance gain, we wanted to have. In fact, it would even create a mega-lag. We do not want that, do we? Whenever that happens, it's best to turn off 'automap', like this.
~~~C#
Kthura.automap=false;
/// Do all the change objects here
Kthura.automap=true;
MyMap.Layer["MyLayer"].TotalRemap();
~~~
Please note that just turning Ktura.automap back to true will not perform all the backlogged remapping. You'll have to perform the "TotalRemap()" to do that for all affected layers. 

Kthura.automap simply makes sure that everything is remapped when needed, which makes sure you won't forget, and when the changes are little, it's the safer road. Turning it off is handy when you have loads of changes in order not to do any needless remappings. That's all there's to it, folks!