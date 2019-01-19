ALB is designed to be played in organised play sessions, usually within a community. Most communities want to tailor missions for their own needs or style of play. ALB therefore allows you to do this relatively simply.

This page will talk you through how to add a new faction to ALB.

Firstly, you need to unpack the .pbo. If you're not sure how to do this, download the ArmA 3 Tools software from Steam (click on Library>Tools) then right click on the ALB .pbo (Steam missions can usually be found here: My Documents\Arma 3 - Other Profiles\YOUR PROFILE\Saved\steam) select PBO Manager and extract the file to My Documents\Arma 3 - Other Profiles\YOUR PROFILE\Missions. This gives you all of the scripts etc. that make up ITC Air Land Battle. They are also found in this respository, by clicking on Code, then Clone or Download:

![](https://i.imgur.com/y1Lihxa.png)

Ok, so you will have to edit the following scripts to add a new faction:

[preinit.sqf](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/Core/preinit.sqf)

[Description.ext](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/description.ext)

[loadouts.hpp](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/tb3/loadouts.hpp)

[arsenal.sqf](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/Core/functions/Logistics/arsenal.sqf)

[supplybox.sqf](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/Core/functions/Logistics/Supply/supplybox.sqf)

[equipment.sqf](https://github.com/Herbiie/ITC-Air-Land-Battle/blob/master/Core/functions/Logistics/equipment.sqf)


This tutorial will go through the adding of a CSAT faction to ALB (this faction is already included).

The first thing to do is to add the faction to the parameters. This is done in the description.ext file, under the Params class, in the Faction parameter class:

![](https://i.imgur.com/HNXbJTS.png)

Add an extra value, in this case 7, and add the name of the faction as it will appear in the parameters ingame:

![](https://i.imgur.com/d7j32rX.png)

Remember to save the document after every change. Any computer can crash, and unforseen events can lead to you losing all of your work. For example, my pet ferret once jumped up and turned off my PC. The bastard.

Now in the preinit.sqf we have to tell the mission what it means if the Parameter is set to 7:

![](https://i.imgur.com/Cp5OywW.png)

Next we need to define loadouts for the faction. These are defined in the [https://github.com/Herbiie/ITC-Air-Land-Battle/tree/master/tb3](tb3 folder). Each Faction has their own .hpp file, which are then combined in the loadouts.hpp file, with #include FILE.

Copy and paste the nato.hpp file and rename it to be the name of your faction, in this case CSAT:

![](https://i.imgur.com/zZndOqc.png)

Within the new .hpp file, replace the classes of NATO, NATOACRE, NATOTFAR and NATOAI with your faction and the suffix:

![](https://i.imgur.com/NrvfZ1I.png)

Then, using the tb3 loadout system, create your loadouts. The system is fairly easy to understand - every loadout within each class is simply variations from the baseunit. Full documentation can be found [here](https://github.com/toadball/tb3_gear.VR).

The player classes will only need the loadout "R" defined, whereas the AI class needs TL, SL, R, OF, AR and MED defined. Randomised gear is possible by adding several items in an array.

Add the new .hpp file to the loadouts.hpp file:

![](https://i.imgur.com/MgrJSFO.png)

Still Not Finished...