A mod that allows the AI to dynamically lay minefields in both defensive and harassing scenarios.

[Video explaining DAM](https://www.youtube.com/watch?v=f3JZVhqHOZg)

[Demo Mission for DAM](https://mega.nz/file/zm5Aga5C#cm2CbMsRF4XGUmft4JjnTBiyB4mCvYr3kMQ-Ryqf6S4)

I really wanted to get the AI able to utilize yet another tool in the arsenal of warfare that allowed for the AI to pose a greater threat without just increasing their numbers. Combine this with my PERSIST mod, and AI are able to lay minefields that last many operations into the future. A field of punji traps may only be noticed when your squad finally stumbles into them weeks later.

## DYNAMIC AI MINEFIELDS CORE FEATURES:
### Taskforce Detection:
Each side will look at its own friendly groups as well as the enemy groups it has knowledge of, and attempt to sort them into Taskforces. If enough groups are near each other in an area, that area will become a Taskforce, and minefield laying objectives will begin to be created. The system also keeps a memory of groups it sighted in an area, even if they proceed to then lose sight of those groups. It will also check if enemy forces are spotted using vehicles, and if so will instruct their mine laying groups to ensure they have at least one AT mine to place in any field opposing that force.

Important to note: there is no 'BLUFOR' taskforce or 'OPFOR' taskforce. Each side considers itself friendly, any hostile side as 'enemy' and any allied or civilian side is disregarded.

### Minefield Goals:
The AI have three different minefield types they can possibly lay. Mines will face the direction of relevance, such as the enemy Taskforce they are defending their friendly Taskforce from, which is important for tripwires and claymores.

First is defence, which they will attempt to lay between their own Taskforce and an enemy one. These are the biggest minefields with the tightest spacing. They will attempt to place it far enough from the centre of the friendly Taskforce that they won't cause major issues, but close enough that they can actually engage hostiles attempting to cross the minefield.

Second is intercept. Enemy groups spotted in one cycle, and then spotted again in another cycle will be checked to see how far they travelled. If they travelled far enough (1200 metres) then they will be considered eligible for interception, and an objective will be created between their two points of movement. This is intended to allow forces to lay mines on routes of enemy movement, with the hope that they'll use the road again on a return. These minefields contain the least mines with the largest spread.

Third is interdict, which attempts to split enemy Taskforces with a minefield and make logistical or QRF movement between the two forces dangerous. These minefields are of a medium nature, with a reasonable mine count and spread.

Generated objectives will eventually disappear if not fulfilled for a long period of time as a fail safe.

### AI Mine Safety:
Thanks to both vanilla systems and a safety system while the mines are being laid, AI will not trigger the mines while the field is under construction and once it is built will intelligently avoid standing on their own mines. There is a reported issue that for some reason wheeled vehicles will not avoid mines, but this was only reported in the editor, with correct behaviour on dedicated servers.

In Vanilla, AI who know about a mine will do their best to not stand on it. Mines can be revealed in a number of ways, commonly by being the one who placed it or by using a mine detector. DAM automatically reveals mines to all friendly sides and civilians, so if BLUFOR and GUER are friendly, then BLUFOR's minefields will be revealed to BLUFOR, GUER and CIVILIAN. Mine knowledge is always shared by the entire side. If one unit spots a mine, the entire side sees it. 

During placement, the mines are disabled simulation due to the mine knowledge seemingly being heavily slowed on a server. When either the group is done building the minefield, are all dead, are out of mines or the fail-safe clause activates, the mines will enable simulation and become armed. This should give sufficient time for the side to recognise the mines exist.

### Exclusion Zones:
When an objective is created or a minefield actually laid, the system will create an exclusion zone around it to prevent further minefields from being placed on the same position. This is what PERSIST will actually record in order to make sure the AI remembers they built a minefield on that location last time. Exclusion zones (with the exception of permanent ones placed by the Exclusion Zone module) will be removed if there are no longer enough mines in the exclusion zone area, allowing the AI to rebuild a minefield once defused or destroyed.

### Mod Compatibility:
DAM has integral support for LAMBs and ACE. The Minefield groups will automatically disable LAMBs systems on them to allow them to place mines easier, and if using ACE then the AI will consider vanilla IEDs as eligble mines to be placed using an exception system. They will also consider Large IEDs as anti-tank mines capable of damaging vehicles. This mod is compatiable with PERSIST, and will save both the minefields themselves if configured correctly but also save the exclusion zone around the minefield that prevents the AI from endlessly building minefields in the same spot. Modded mines should be compatiable if they follow similar naming schemes to ArmA 3 Vanilla or SOG PF mines. Punjis, tripwires and proximity claymores are all functional.


### Known Issues:
- Mine detection in inventory (aka knowing if an AI is carrying a mine) is not a reliable system due to differences in how both modders, CDLCs and ArmA 3 vanilla organises their classnames. If you discover a mine is not working, please provide me the EXACT type of mine and name of the mod, and I will attempt to add an exception to include it. The system works by detecting what classnames the AI have in their inventory (so for example ATMine_Range_Mag) and converting that to the actual mine name (so ATMine). The issue is that vanilla names their mines all sorts of different things, and it's entirely possible mods will do the same. SOG PF is actually completely consistent, unlike vanilla.

The mod is covered under an APL-ND licence, with the following message: Please contact Rimmy if you'd like to make alterations to these scripts or release derivatives. If the mod is missing a feature you require, please contact Rimmy#0001 preferably on discord ( discord.gg/rimmy ) and assuming the feature is possible I will attempt to merge it into PERSIST. I'd like to avoid too many derivative versions in favour of making the core version feature more choice in how it operates.