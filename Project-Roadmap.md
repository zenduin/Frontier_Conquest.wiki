Phase 1: Initial Mod Development

This phase is mostly complete, current features:
Victory Points are tracked based on faction.
Conquest Bases are worth different amounts of points depending on what type of entity they are near (Planet, Moon, Asteroid).
Planets and moons are the same to SE so we use their size do differentiate. This is configurable using slash command.
Points are updated at a certain frequency determined in minutes and configurable using slash commands. This update code is run in a separate thread so as not to slow down the main game thread.
Conquest base status is updated every 30 seconds (not configurable).
The defining characteristics of a conquest base are configurable by slash command and are currently boolean: Cargo container, assembler, refinery, beacon broadcasting @ 50km (configurable distance).
NYI: adding blocks in-game by their typeId/subTypeId & quantity required via slash command. IE: /conqreq 2 LargeNaniteFactory
Using /conqbase command on a base tells you if it is a valid conquest base, or if not targeting a base it tells you if this is a suitable location for a base.
NYI: remove /conqbase command, add the info to ConquestBeacon block's detailedInfo.
Planet, Moon, Asteroid bases can be disabled by setting their point value to zero.
LCDs can show the current leaderboard with current points, and current amount of bases.
BUG: Factions not in order.
Using /conqlb command shows a dialog with all faction's current points, and current number of bases sorted by number of points.
Exclusion zones are implemented, you can define zones (a sphere) where conquest bases are invalid.
Conquest bases can be of only one type (Planet, Moon, Asteroid) in current SE API, asteroids and rocks on planets are the same.
NYI: Custom "ConquestBeacon" block shows info about the current conquest base and replaces the normal beacon in requirements. Add entry in Config file to say if old bases have been upgraded, then replace current normal beacons on valid conquest bases with ConquestBeacon
NYI: ConquestBeacon block will have a toggle option to allow/disallow building on the grid (so attackers cannot build warheads on a conquest base to aid in attacking it).
NYI: Non-Functional blocks (concrete, armor blocks, stuff not shown in terminal), doors (hangar and normal types), conveyors, and connectors on conquest bases will be invulnerable so long as there are turrets owned by the grid owner nearby on a separate grid (cannot have turrets on the actual conquest base and be invulnerable) and for a configurable time period (time set in the ConquestBeacon plus a server-specific time defaulting to 24hrs) after those turrets have been eliminated (similar to EVE online mechanics). If a base's defenses are eliminated, the owner can maintain his base's invulnerability by establishing new defenses (and the attacker can put down defenses to prevent this).
NYI: Conquest bases will receive a boost to the effectiveness of upgrade modules (vanilla modules on the conquest base grid get replaced by upgraded version when the base becomes valid, and replaced again when it is invalid).
NYI: Conquest bases will be allowed to use Nanite Control Factories to mine (ore locators located elsewhere will be disabled)
NYI: Mining will be disabled within broadcast radius of ConquestBeacons unless you own that beacon (does not include hand drills).
NYI: Building will be disabled within broadcast radius of ConquestBeacons unless you own that beacon or that conquest base has no defenses (under attack)
NYI: Conquest bases will collect taxes from NPCs and then deposit those funds into the account of the faction leader of the faction that owns the base.


Phase 2: Persistence Mode

These features will be added to allow for a conquest type game to continue in a persistent world.

Conquest bases will be worth Influence Points (we can call them Conquest Points).
Conquest Points will determine how many grids/what size grids you are allowed to have depending on how you want to use them.
Ships require licenses (a custom block that looks like a plaque), this license determines what class your ship is and thus how many of each blocktype/subtype you are allowed to have on that grid, larger class ships require more conquest points.
You can choose to use your conquest points on many small ships or one large ship.
Conquest points are tallied every hour (they don't accumulate) and represent your influence on the map (more important bases are more points and more bases is more influence).
Conquest points will decay if you lose conquest bases, and if you don't have enough points to support the ships you have licensed, your oldest ship will lose it's license and start to decay.
Ships that are unlicensed will decay at a configurable rate (functional blocks will be damaged) until all functional blocks are destroyed (then your automated grid cleanup can delete them).




