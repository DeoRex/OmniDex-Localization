# OmniDex for Star Citizen • English localization

OmniDex is a custom English `global.ini` for Star Citizen. See **hauling routes**, **salvage ships and locations**, and **possible blueprint rewards** before accepting a contract. Check weapon and ship component stats in item descriptions, look up faction reputation guides in mobiGlas, and choose which ships appear first at the ASOP terminal.

**[Download OmniDex 5.0.0 for Windows (ZIP)](https://github.com/DeoRex/OmniDex-Localization/releases/download/v5.0.0/OmniDex-Localization-5.0.0.zip)** · [Compare default and OmniDex contracts](https://deorex.github.io/OmniDex-Localization/) · [Install on Windows](#install-on-windows) · [Latest release and checksum](https://github.com/DeoRex/OmniDex-Localization/releases/latest)

**Star Citizen 5.0.0 LIVE · English · Build 13486822**

Extract the ZIP and drag `Data` into `LIVE`. No installer or background app is required. Check the latest release after a game patch.

[Hauling routes](#compare-hauling-offers) · [Salvage claims](#salvage-rights) · [Faction Rep Guide](#rep-guide) · [Contracts and blueprints](#contract-list-and-briefings) · [Equipment stats](#equipment-and-resources) · [ASOP fleet sorting](#organize-your-asop-fleet) · [Update or restore](#update-or-restore)

**Made by the Community.** OmniDex is an unofficial Star Citizen fan project by DeoRex. It is independent of the Cloud Imperium group of companies. Star Citizen and all third-party content belong to their respective owners.

[Distribution notice and CIG policies](#distribution-notice)

## Compare hauling offers

Which Covalex hauling contracts make a round trip? Both the 160k and 163k offers say **Direct Medium Cargo Haul** in the standard list. OmniDex shows that the first goes from Orison to Seraphim and the other brings you back. [See all four city and station pairs](#city-shuttles-and-hauling).

| Star Citizen default | OmniDex |
| :---: | :---: |
| <img src="screenshots/planetary-hauling-cig.webp" alt="Covalex hauling offers showing rank, haul type and payment" width="303"> | <img src="screenshots/planetary-hauling.webp" alt="The same list with Orison to Seraphim on the first offer and Seraphim to Orison on the third" width="356"> |

## Install on Windows

Already using a custom localization? Save a copy of your `global.ini` outside `LIVE` before replacing it.

1. Close Star Citizen and extract **OmniDex-Localization-5.0.0.zip** from the [release assets](https://github.com/DeoRex/OmniDex-Localization/releases/latest).
2. In the RSI Launcher, select **Star Citizen → LIVE** and choose **Settings (gear) → Show in Explorer**.
3. Drag the extracted **`Data` folder into `LIVE`**. Start the game and look for **DeoRex's OmniDex 5.0.0** on the play screen.

**Where does global.ini go?** The final path is `LIVE\Data\Localization\english\global.ini`. A fresh English install may have no `Data` folder. Copying the folder from the ZIP creates the full path.

## Rep Guide

To find a faction reputation guide in Star Citizen, open **mobiGlas → Rep**, choose a faction and select **Rep Guide** beside **Career**. Rep Guide replaces the Dossier tab. Career still shows your standing.

![The red circle marks Rep Guide beside Career on the Adagio Holdings reputation screen](screenshots/rep-guide-tab.webp)

Start with **Overview** for your rank. For example, an Adagio applicant can take a nearby 300 or 500 aUEC claim in an armed ship. Strip the guns for resale before destroying the wreck if you want to recover the fee.

![Adagio Holdings guide showing starter claims in Stanton and how to unlock the next salvage tier](screenshots/rep-guide-adagio.webp)

Scroll down for **Where to Go**, **What to Run**, **Requirements**, **Base Rep** and **Field Tips**. If the wheel skips a section, drag the scrollbar. Some jobs require standing with both the employer and a guild.

The guide covers 42 faction and contact records. Some entries only have a starting tip or a note about unconfirmed rewards. Seven records lack separate text fields, and a few profiles reuse a field twice. Contract availability and actual reputation gains can vary.

## Screenshots

### Salvage rights

OmniDex shows the ship in blue with the location beside it. In the example on the right, you can spot three claims at **HUR-L4** without opening a briefing. Look for the Hammerhead, RAFT and Prowler.

| Star Citizen default | OmniDex |
| :---: | :---: |
| <img src="screenshots/salvage-rights-cig.webp" alt="Default salvage offers start with the claim number and include the full ship name" width="302"> | <img src="screenshots/salvage-rights.webp" alt="OmniDex salvage claims show the Hammerhead at HUR-L4 and the MOLE at HUR-L2 above their claim numbers" width="412"> |

<details>
<summary>Mercenary and bounty contracts</summary>

The default lists below show how the game labels each contract. The OmniDex examples that follow come from different offer lists.

| Mercenary, default | Bounty Hunter, default |
| :---: | :---: |
| <img src="screenshots/mercenary-cig.webp" alt="Default Foxwell, Combat Gauntlet and Covalex recovery titles" width="324"> | <img src="screenshots/bounty-cig.webp" alt="Default bounty offers with the risk level after the target name" width="325"> |

**OmniDex Mercenary** highlights difficulty, recovery ships and reward tags. The Routine Patrol briefing lists reputation, encounters and possible blueprints.

![Foxwell patrol showing reputation, ship encounters and blueprint rewards](screenshots/mercenary.webp)

**OmniDex Bounty Hunter** puts the risk level first. The selected Reclusive Bounty shows the target ship and each wave of escorts.

![Extreme risk bounty with a Polaris target and hostile waves](screenshots/bounty.webp)

</details>

<details>
<summary>Compare the Verdict LMG, ADP Core Grey and SparkFire</summary>

**Verdict LMG** adds loot and blueprint tags, damage per shot and the performance of each fire mode.

| Star Citizen default | OmniDex |
| :---: | :---: |
| <img src="screenshots/verdict-cig.webp" alt="Verdict LMG with battery, fire rate and effective range" width="340"> | <img src="screenshots/verdict.webp" alt="Verdict LMG with acquisition tags, fire modes and damage falloff" width="340"> |

**ADP Core Grey** shows the shop price beside the item name. Its radiation figures match the capacity and dissipation values at the bottom of the default tooltip.

| Star Citizen default | OmniDex |
| :---: | :---: |
| <img src="screenshots/adp-core-cig.webp" alt="ADP Core Grey with damage reduction, temperature and radiation stats" width="340"> | <img src="screenshots/adp-core.webp" alt="ADP Core Grey with shop price, protection and dismantling yield" width="340"> |

**SparkFire** shows the drive size, class and grade in the title. The performance section includes spool time, cooldown and estimated travel time over 10 Gm.

| Star Citizen default | OmniDex |
| :---: | :---: |
| <img src="screenshots/sparkfire-cig.webp" alt="SparkFire quantum drive with class, grade and quantum speed" width="340"> | <img src="screenshots/sparkfire.webp" alt="SparkFire with performance, fuel efficiency and dismantling materials" width="340"> |

</details>

<details>
<summary>More OmniDex equipment examples</summary>

| Arlington Everglade | SureStop shield |
| --- | --- |
| ![Arlington Everglade rifle fire modes, recoil and reload times](screenshots/arlington.webp) | ![SureStop shield capacity, regeneration and recharge delays](screenshots/surestop.webp) |

| NDB-30 repeater | Pitman mining laser |
| --- | --- |
| ![NDB-30 repeater damage, capacitor shots and dismantling yields](screenshots/ndb-30.webp) | ![Pitman mining laser range and modifier values](screenshots/pitman.webp) |

</details>

<details>
<summary>Compare Fleet Manager labels and check the game version</summary>

The fleet lists differ, but both show the **Aegis Reclaimer**. Compare its name and location in each view.

**Star Citizen default**

![The Aegis Reclaimer at CRU-L1 Ambitious Dream Station](screenshots/fleet-manager-cig.webp)

**OmniDex**

The Reclaimer appears in the 21xx salvage group with its size, armament and crew tag. Its location fits on one line as CRU-L1.

![The Reclaimer with the 2110 sorting prefix, Salvage role and S6 size at CRU-L1](screenshots/fleet-manager.webp)

**Game and localization versions**

![OmniDex version and compatible game build on the play screen](screenshots/play-screen.webp)

</details>

## Contract list and briefings

Look for **[BP]** on contracts with a possible blueprint reward. **[BP]**\\* indicates conditions may vary by contract, rank or location. Check the briefing before accepting. Neither marker guarantees a particular blueprint.

Several Covalex routes share a title. Open Details to check blueprint eligibility and possible rewards for the contract.

Stanton Lagrange stations use short codes such as **CRU-L1** and **ARC-L1** on route cards and the map. Objectives and the HUD tracker still request full addresses. Clinics keep their full names.

| Code | Station |
| --- | --- |
| ARC-L1 | Wide Forest Station |
| ARC-L2 | Lively Pathway Station |
| ARC-L3 | Modern Express Station |
| ARC-L4 | Faint Glen Station |
| ARC-L5 | Yellow Core Station |
| CRU-L1 | Ambitious Dream Station |
| CRU-L4 | Shallow Fields Station |
| CRU-L5 | Beautiful Glen Station |
| HUR-L1 | Green Glade Station |
| HUR-L2 | Faithful Dream Station |
| HUR-L3 | Thundering Express Station |
| HUR-L4 | Melodic Fields Station |
| HUR-L5 | High Course Station |
| MIC-L1 | Shallow Frontier Station |
| MIC-L2 | Long Forest Station |
| MIC-L3 | Endless Odyssey Station |
| MIC-L4 | Red Crossroads Station |
| MIC-L5 | Modern Icarus Station |

### Repeatable missions

Blue **[REP]** marks a reputation run and **[$]** marks a money run. These recommendations depend on your travel time, equipment and available buyers.

Combat Gauntlet keeps the scenario number on the first line and the recommendation on the second. Prices and blueprint eligibility can vary.

### City shuttles and hauling

**Direct** appears in blue, followed by the job and rank in white. The route appears below it. Blue marks major hubs. Smaller stops such as ARC-L1 and PSS-Delta stay white.

For a short reputation run, match the two names in the same row in either direction. A route between two blue names can still cross the system. For example, Seraphim to Orison is a local shuttle, while Seraphim to Lorville takes you to a different planet.

| City on the card | Orbital stop on the card | Spaceport | Orbital station |
| --- | --- | --- | --- |
| Area18 | Baijini | Riker Memorial Spaceport | Baijini Point |
| Lorville | Everus | Teasa Spaceport | Everus Harbor |
| New Babbage | Tressler | NB Int. Spaceport | Port Tressler |
| Orison | Seraphim | August Dunlow Spaceport | Seraphim Station |

Offer cards use compact names where the game provides a separate mission name. For example, **Yela ArcCorp 157** expands to **ArcCorp Mining Area 157 on Yela** in the objective. Both the objective panel and HUD tracker request full addresses for pickups and deliveries. A site with a single shared label can still show the same text in both places. Longer names may wrap.

The first line gives the haul size and rank when supplied. The next line shows pickup > drop-off. For multi-stop jobs, **From** marks the shared pickup and **To** marks the shared drop-off. Check the itinerary for individual stops on circuits and line hauls.

A fixed SCU figure in a hauling title is the listed cargo volume. Check the briefing for the largest container and the manifest for variable loads.

### Deliveries, mining and player bounties

- **Pickup > drop-off** shows the route when the contract supplies both locations. **1st** shows the first listed pickup and drop-off. Check the itinerary for additional stops and which package goes where. Some shared titles lack consistent route fields.
- **Purchase orders** show the drop-off on the second line. Blue brackets name required minerals when the game data confirms them. [Borase + Silicon + 5 more] means both named materials are required along with five others. [2 minerals] means the pair varies. Check the objectives for the full order.
- **PvP bounties** show the player name in blue above the contract title.

### Salvage and recovery

Salvage claims show the short ship name in blue brackets followed by the location, for example `[HAMMERHEAD] | HUR-L4`. The claim number and salvage rights appear on the next line. The briefing retains the full ship label. Fleet Manager names and sorting numbers are unchanged.

Cargo recovery offers show the mission name first. On the next line, the bracketed hull identifies the recovery target. The location after the divider comes from the same field as the pickup site in the briefing. The delivery destination stays in the briefing. Long addresses can wrap. A slash separates possible hulls on shared jobs. Prices on salvage claims show the configured buy-in, separate from the payout. Confirm the offer before accepting. Turn-in contracts can require components as well as material. A recovery objective does not establish salvage rights.

Medium Covalex and Red Wind recoveries identify the A2 Hercules in the title. Open the briefing for hostile ship totals and wave details where available. Counts cover all configured waves, including reinforcements. An uncrewed cargo ship can have hostile escorts. Missing threat information never guarantees a safe site.

When available, the description starts with encounter warnings, equipment, rewards, ship details and blueprint lists. The original briefing follows. Base reputation is shown only for matching fixed game-data rewards. Live bonuses, penalties and mission outcomes can affect the final award. Missing amounts mean the value is unconfirmed.

**Ship In Distress** shows the short ship name in the offer list. Briefings omit personal cooldown estimates because a single description can cover several different timers. Some earlier screenshots still show those estimates.

### Mission objectives

Some offers, including Mercenary contracts, show the briefing without a Primary Objectives panel. The game controls when objectives appear. After accepting, track the contract to see the current objective on the HUD.

### Contract tags

Difficulty comes first where known. VLRT through ERT are bounty risk levels. Yellow, Orange and Red are written in the same blue highlight as other tags.

A site tag identifies a stop or objective. It does not guarantee an indoor fight. A shared title can omit the tag when destinations vary.

| Tag | Site |
| --- | --- |
| [PAF] | Platform Alignment Facility |
| [OLP] | Orbital Laser Platform |
| [Bunker] | Underground facility |
| [ASD] | ASD site or lab |
| [DC] | Distribution center |
| [QV] | QV Breaker station |
| [Kareah] | Security Post Kareah |
| [Asteroid Base] | Asteroid base interior |
| [Cave] | Cave |

### Reading ship and blueprint details

Ship counts describe configured waves. Reinforcements and allied help can depend on mission events. A ship tag identifies an encounter, without promising a salvageable wreck.

Blueprint lists show possible items. A percentage refers to the pool roll. It does not give the chance for each item. System, region and order labels identify alternatives when multiple contracts share one description. A label of "During mission" refers to a reward tied to mission progress. Server availability and actual drops can vary.

### Event points

The category in brackets shows which event track receives the points. The same points count toward the event total. On shared descriptions, use the value matching your destination, requested material or Decari pod count. A party split shows the total available to the group. Event availability depends on the server.

## Equipment and resources

Radar tooltips list power pips, minimum and maximum aim assist ranges, and the retention buffer first. The buffer shows how far an existing lock can persist beyond the assist range. For the BroadSpec, match the S2 or S3 block to your radar size.

The number in brackets after a mineable resource name, such as Gold [3585], is a reference radar signature. Individual rock variants and combined contacts can give different readings.

[Shop] marks an item listed for in-game purchase. Prices are reference amounts in aUEC. Stock and prices vary by location. OmniDex uses player reports from UEX via [EverArk](https://everark-sc.com/en/gear) where matched. Some earlier listings have not been reconfirmed. A missing price means OmniDex has no reliable amount for that entry.

[BP] means the item has a recorded blueprint. A blueprint alone does not establish a shop sale or a loot drop. [Promo] includes past event merchandise and promotional editions.

For equipment, [Loot] means the item can appear as loot. This includes gear recovered from NPCs and bosses, as well as items tied to events. OmniDex checks individual variants against the game files and [Loot Verse](https://loot-verse.com/). Some variants share a name. A [Loot] tag means at least one variant using that name has a loot source. An item without a source tag may still be obtainable. Availability can change. The tag does not indicate drop frequency or resale value. A program tag such as [Subscriber] describes a distribution source. The same item can also be found in game. [Pledge] means the item has been offered through the pledge store, sometimes as part of a bundle. It may also be available through loot or crafting.

[Wikelo] includes fixed trades, random prizes and gear supplied with a trade reward. The Snow Camo FarSight comes mounted on the Snow Camo Zenith. [Prison] identifies gear issued to inmates at Klescher. [Reward] can refer to past events. BP:Y means the item has a recorded blueprint. Some blueprints were offered only during events.

## Read a tractor beam label

- **[S2 MIL-A] FR-76 [Shield]** means size 2, military class, grade A. The final tag identifies the component. Grade describes the model. It does not report wear or remaining health.
- **MIL** military, **CIV** civilian, **IND** industrial, **STL** stealth, **CMP** competition. Some specialized parts have no published class or grade.
- **[S3] CF-337 Panther Repeater [Energy]** shows weapon size and damage family. Guns use **[Ballistic]**, **[Energy]** or **[Distortion]**. Rocket launchers use **[Rocket Pod]**.
- **[S1 CS] Spark Missile** shows the size and seeker. **CS** means cross section, **EM** electromagnetic and **IR** infrared.

## Organize your ASOP fleet

Move one ship to the top, group ships by what you use them for, or put your entire fleet in your own order. OmniDex reserves **0000–0999** for you. With the ASOP terminal sorted by **name, ascending (A–Z)**, your ships appear in numerical order, lowest first. Vehicles you leave alone follow in their standard OmniDex groups.

### Find the ship list

1. Close Star Citizen. In the RSI Launcher select **LIVE**, click the **gear icon (Settings)** and choose **Show in Explorer**.
2. Open `Data\Localization\english`. Save a backup of the active `global.ini` outside the game folder. Right-click the active file and open it in a plain-text editor such as Notepad, Notepad++ or VS Code.
3. Select the line below and press **Ctrl+C** to copy it. In the editor press **Ctrl+Home** to go to the top, **Ctrl+F** to open Find, **Ctrl+V** to paste, then **Enter**. Use plain-text search with regular expressions turned off.

   ```ini
   vehicle_NameAEGS_Avenger_Dead=6250 (Interceptor) S2 Advocacy Avenger
   ```

   This is the first entry in the main ship list. If you have already changed its number, search for just `vehicle_NameAEGS_Avenger_Dead=`.

4. Press **Esc** to close Find. Scroll through the list or press **Ctrl+F** again and type your ship's name, such as `Drake Vulture`. Press **F3** or click **Find Next** until you see the right variant on a `vehicle_Name` line with four digits after `=`. Skip descriptions and short names. If a vehicle lacks a four-digit prefix, leave it unchanged.

### Set your order

Change **only the four digits after the equals sign**. Keep the leading zeros, the space and everything else on the line. Edit the existing line once. Avoid Replace All.

**Before**

```ini
vehicle_NameDRAK_Vulture=2150 (Salvage) S2 Drake Vulture [2x1]
```

**After**

```ini
vehicle_NameDRAK_Vulture=0010 (Salvage) S2 Drake Vulture [2x1]
```

For example, give your Vulture `0010`, your Avenger Titan `0020` and your Buccaneer `0030`. They appear in that order before the standard groups. Give the 85X `0015` later to put it between the Vulture and Titan without renumbering anything else.

- Start at `0000` if you like. Use unique numbers for an exact order. A shared number groups vehicles together without specifying which comes first.
- Edit variants separately. Copies that share one name entry also share its number. The prefix can appear anywhere the game displays that name.
- Press **Ctrl+S** to save, keeping the filename `global.ini` and the original **UTF-8 with BOM** encoding. Relaunch LIVE and check the ASOP terminal in ascending name order.
- To undo an edit, find the same key in a clean copy of this release and restore its original four digits.

### Read the fleet labels

OmniDex groups ships by use. A variant can sort by the capability that sets it apart from the rest of its family. The numbers 17xx, 51xx and 53xx group torpedo, multirole and utility craft respectively.

- Interdiction includes ships equipped to disable targets. [EMP] alone does not indicate quantum control. Look for [QMP] or [QED] for that capability.
- [Stealth] identifies a stock armor multiplier of 0.75 or lower on each of IR, EM and cross-section. Actual detection depends on the fit and operating conditions.
- ASOP shows cargo capacity. [Hauler] marks a secondary hauling role. [Extra QT Fuel] marks the Rambler’s additional quantum tank.
- [Duo] calls out a useful second operator. [Crew] highlights multiple stations. In [2x4,2x3], the first pair is two size 4 guns and the second is two size 3 guns. OmniDex highlights the main armament. Some labels include linked turrets or the available mount size. Check the installed fit and crew assignments before counting on every gun firing from the pilot seat.
- A driver turret accepts driver control. A remote turret can have a separate operator. Entering its camera and firing linked guns from the pilot seat are different actions. A base fit gives the standard hull’s equipment as a reference for a paint or variant.
- [Cargo Bed] identifies the PELICAN’s freight module. [Modular] marks a configurable hull. The MPUV needs a fitted module for freight. The 1C grid measures 4 SCU and the 1T rack measures 16 SCU. Grid volume alone does not establish door clearance.
- [3xS5 Msl] highlights the Harbinger’s three size 5 missiles. Missile and torpedo loads can change.

### Picking a vehicle

A primary role tells you why you would retrieve the vehicle. A variant can sort separately when it adds a different working capability. The name keeps the ship model even when a role changes.

- Hauler identifies ships worth choosing for freight contracts or commodity runs. Small freight variants qualify for starter work. [Hauler] highlights a meaningful secondary freight role, including the Prowler Utility. ASOP shows total capacity. Check the largest required container and your route before accepting.
- [Camera], [Sensor] and [Fabrication] identify fitted hardware. [No QT] highlights local transfers. A fitted mount does not guarantee a working gameplay loop.
- The 41xx group contains support ships. 52xx covers scouts and 71xx covers shuttles. Ground vehicles use 81xx for air defense, 87xx for mining, 88xx for support and 89xx for armored personnel carriers.
- ATLS sizes follow the suit record. A GEO’s S0 mining head is separate from the S1 suit.

### Standard groups

| Range | Examples |
| --- | --- |
| 0000–0999 | Your personal order, empty by default |
| 1000–1999 | Warships, carriers, gunships, bombers and dropships |
| 2000–2999 | Mining, salvage, industrial, refining and construction |
| 3000–3999 | Hauling, refueling, repair, towing, passenger and touring |
| 4000–4999 | Medical, support, interdiction, data, science and reporting |
| 5000–5999 | Expedition, multirole, scouting and utility |
| 6000–6999 | Fighters, interceptors and dogfighters |
| 7000–7999 | Snubs, shuttles and racers |
| 8000–8999 | Ground vehicles and gravlev |
| 9000–9999 | Mechs |

Standard codes group similar ships and can repeat. In `2150`, the first two digits identify salvage, the third places size S2 within that role, and the last distinguishes some variants. You can ignore that convention in the personal range.

## Update or restore

Close Star Citizen before changing files.

- **Update** by copying the new `Data` folder into `LIVE` and allowing Windows to replace `global.ini`. If you customized your ASOP order, save a copy first and transfer your prefixes by vehicle key.
- **Disable** OmniDex by moving `LIVE\Data\Localization\english\global.ini` outside the game folder. To restore another localization, put its saved `global.ini` back in the `english` folder.

### Why do I see missing text or @ labels after a patch?

A new Star Citizen build can change the text keys. Disable OmniDex and check the same screen again. If that fixes the labels, check the [latest compatible release](https://github.com/DeoRex/OmniDex-Localization/releases/latest) before reinstalling. To [report a problem](https://github.com/DeoRex/OmniDex-Localization/issues/new), include the game build, screen, item or contract name and a screenshot with personal details hidden.

## Credits and scope

*DeoRex's OmniDex [Localization] · Enhanced Information for the Informed Citizen*

OmniDex uses CIG’s English localization. [MrKraken’s StarStrings](https://github.com/MrKraken/StarStrings) was a reference during development. Some missing labels use OmniDex wording inferred from game records. This version targets LIVE only.

## Distribution notice

OmniDex adds information to Star Citizen's existing English localization. Cloud Imperium Games (CIG) may ask me to stop distributing it at any time. If CIG asks, I will stop distribution and promptly remove the localization from this repository and all release downloads I control.

Use this community localization at your own discretion. See the [Community Localization Update](https://robertsspaceindustries.com/spectrum/community/SC/forum/1/thread/star-citizen-community-localization-update), [RSI Terms of Service](https://robertsspaceindustries.com/en/tos) and [fan localization policy](https://support.robertsspaceindustries.com/hc/en-us/articles/360006895793-Star-Citizen-Fankit-and-Fandom-FAQ).
