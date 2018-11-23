ITC Air Land Battle's core features are:
* Securing of towns
* Deployment Points
* Bases
* Missions

## Securing of towns
ITC Air Land Battle automatically finds map locations that are not military to set up as civilian towns. These towns are each assigned a number of points. How many points a town has defines it's current state.

At the moment, towns only have 2 states - secure and insecure. A town is insecure if it has less than 100 points. A town becomes secure when it has more than 100 points.

When a town is insecure it generates random insurgent patrols and its marker will be red.

When a town is secure, it stops generating patrols and its marker will be green.

Towns gain points if you successfully complete missions near them or kill insurgents near them, and lose points when players or friendly AI take casualties. Currently each of these events simply selects the closest town to alter the points of.

### Planned features:
Several features are still planned for how towns work.

Rather than simply selecting the closest town, deaths of players and insurgents will have to be within a certain distance of a town to effect it. Crashing a helicopter or jet into the sea should not effect your faction's standing within a certain town, although it will effect the political will to support the operation - presented here as deployment points.

The currently two-state system of either insecure or secure will be replaced by a tiered 5 state system:
1. Insurgents in full control. Insurgents will generate lots of patrols and aggressively attack patrol bases and FOBs nearby. There will be a limited civilian presence in the area. No host nation forces presence.
2. Strong insurgent presence. Insurgents will generate patrols and attack patrol bases and FOBs nearby. There will be some civilians present in the area. No host nation forces presence.
3. Moderate insurgent presence. Insurgents will generate patrols and attack patrol bases and FOBs nearby. There will be some civilians present in the area. Host nation police will patrol the area.
4. Low insurgent presence. Insurgents will generate some patrols and occasionally attack patrol bases and FOBs nearby. There will be civilians present in the area. Host nation police and military will patrol the area.
5. Host nation in full control. No insurgents will patrol or attack patrols bases or FOBs. There will be civilians present in the area. Host nation police and military will patrol the area, and there will be a host nation military fob in the area.

Civilian deaths will have an impact on the town's state, even when caused by insurgents. Civilian deaths caused by friendly forces will have 4x the impact of those caused by insurgents, however.

## Deployment Points
Deployment points are the system by which new assets or bases are generated. They represent the political will to deploy troops and equipment to the theatre.

Deployment points are gained by completing missions and killing insurgents, and lost by players and friendly AI being killed. You can check how many deployment points your faction has at the theatre commander or any base commanders.

Deployment points can be spent at the theatre HQ on new assets or bases by talking to the various staff officers or theatre commander in the headquarters.

### Planned features:
Civilian deaths will also reduce deployment points when caused by friendly forces, however not to the same extent as they will impact towns - no one back home really cares about foreigners getting killed...

## Bases
There are two types of bases that can be deployed via the theatre commander at HQ, patrol bases (PBs) and Forward Operating Bases (FOBs).

Patrol Bases cost 100 deployment points and consist of a small base with an arsenal crate and a base commander. The base commander will be able to tell you how many deployment points you have and assign you missions. The patrol base has a small garrison and a single patrol. If FOB attacks are enabled, the patrol base will come under sporadic mortar or small arms fire, with a 16% chance of an attack every 10 minutes (average of 1 an hour). The PB is equipped with a counter battery radar and warning siren.

Forward Operating Bases cost 500 deployment points and consist of a larger base with an arsenal crate and a base commander.  The base commander will be able to tell you how many deployment points you have and assign you missions.  If FOB attacks are enabled, the FOB will come under sporadic mortar or small arms fire, with a 16% chance of an attack every 10 minutes (average of 1 an hour). The FOB is equipped with a counter battery radar and warning siren.

All bases have respawn points.

### Planned features:
FOB attacks will also be dependent on the security state in the closest town - the less secure the town the more attacks.

FOBs & Area HQs will be able to assign you Operations (see below).

There will be 2 additional types of base that you can deploy:
An observation post (OP) that produces no patrols and does not have an arsenal crate but that does have a small garrison. Missions cannot be generated however the OP will be equipped with some heavy weaponry to enable it to provide fire support. OPs will be useful places to provide over watch or use as a protected regroup point. OPs will also come under attack if FOB attacks are enabled. OPs will not have respawn points. OPs will cost 50 deployment points.

An area HQ (AHQ) that functions like an FOB but with a larger garrison and 3 patrols. In addition, ground assets such as vehicles will be able to be spawned at an Area HQ. Area HQs will cost 2000 deployment points. When logistics are fully implemented, area HQs will allow you to resupply other bases. When a tiered weapon system is implemented, this can be upgraded at the area HQ.

The arsenal crates at OPs, PBs and FOBs will not be infinite and will require resupply. Resupply will be generated by the theatre or area G4 staff, and will be a mission where a box spawned at the HQ will have to be taken (via land or air) to the base. When it is close enough to the arsenal, an option will appear to 'Resupply Arsenal' which will reset the arsenal crate and delete the resupply box.

## Missions
There are currently 2 types of missions in ITC Air Land Battle:
* Missions (Also known as Side Missions)
* Operations
* Reactive Missions

Missions are available at PB or FOB commanders. They are selected randomly from the following:
* Destroy Outpost
* Rescue Hostage
* Find and Destroy Vehicle
* Set up Vehicle Check Point
* Defend Helicopter Crashsite
* Destroy roadblock

Completing missions will earn you 20 deployment points.

Operations are designed to be longer missions that will last a couple of hours. Each operation will be designated a random Operation Name. These should be the mainstay of community gameplay. At the moment there is only 1 operation - destroying a series of insurgent outposts. Operations are available at FOBs, and are worht 50 deployment/town points.

Reactive missions occur randomly at or near FOBs, with a 25% chance of a mission every half an hour. There is currently only 1 reactive mission, which is a large insurgent attack on an FOB. Successfully completing a reactive mission is worth 40 deployment/town points.

### Planned features
More missions & reactive missions! The goal is to have at least 20 missions, 5 reactive missions and 10 operations.

Operations will be designed to give you enough time to plan a mission fully with assets and support, and be challenging no matter what artillery or air assets you have. This means that there may be limitations on what you can use due to civilians or the nature of the target (e.g. rescuing several hostages, capturing high ranking insurgents or being unable to destroy certain areas of the objective such as medical vehicles or refugee camps).

The varying types and random locations of missions and operations will hopefully keep them from becoming repetitive and boring, while the fluid nature of ALB should keep things interesting. You could have your whole community gathered round listening to a briefing when the mortar alarm goes off and you all have to scramble for cover while the barrage rains down about the base!