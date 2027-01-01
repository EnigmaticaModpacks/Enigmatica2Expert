### Enigmatica 2: Expert Changelog

## 1.94b

### 🦟 Bugs Fixed

- Fixed a crash at every start after clicking "Update Now" in the Cleanroom Relauncher window [#2252](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2252)
  - Cleanroom Relauncher is updated to 1.4.0, and no longer checks for updates, so the pack stays on the Cleanroom version it's made for

---

## 1.94a

_Existing worlds: run `/bq_admin default load` after updating to get the new and updated quests (on servers, an operator must run it)._

### ✨ Improvements

- Quest book overhaul [#2243](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2243) by ([lekutree](https://github.com/lekutree))
  - New Applied Energistics 2 chapter
  - New Progression chapter, covering ore generation, flight and Twilight Forest progression
  - New quests: Seared Furnace, and an introduction to Gates explaining that they're guidelines, not hard requirements
  - New icons for all chapters, and an updated quest book background
  - Creative Tank is now the first quest in Bragging Rights
  - Advanced Machine Casing, Rainbow Generator and Fusion Core now let you pick between 3 loot chests
  - Empowerer now gives a higher-tier loot chest
- Immersive Engineering quest improvements [#2234](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2234) by ([megDreyer](https://github.com/megDreyer))
  - New quests: More Thermoelectric Power, and Simple Mass Storage (Drawer Controller and drawers)
  - Improved Blast Furnace quest now also asks for the Hopper it needs, and rewards 16 Steel Ingots
  - More guidance on the Coke Oven, Thermoelectric Generator power output and preheaters
- Cleanroom Relauncher now checks for updates, to help when an older cached Cleanroom version is picked up
- Backups older than 14 days are now deleted automatically, and the existing 50 GB limit still applies [#2247](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2247)
  - **This also deletes existing backups**: they are removed when the next backup completes, so copy any you want to keep out of the `backups` folder first
  - To change this, edit `purge.days` (`0` disables it) in `config/AdvancedBackups.properties`. Set `path` in the same file to store backups elsewhere, such as on another drive

### 🦟 Bugs Fixed

- WAILA/Hwyla works on servers again, so it shows AE2 data (channels, online status, etc.) [#2239](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2239)
- Rock Crystal Ore can now be processed in the EnderIO SAG Mill, as intended in 1.93a. Starmetal Ore was used by mistake [#2248](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2248)
- New installs no longer start with the master volume at 0 and the frame rate capped at 30 FPS [#2250](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2250) by ([HeatherComputer](https://github.com/HeatherComputer))

---

## 1.93a

Taking a backup before updating is recommended, as always.

**Important**: Install this version as a **new instance** rather than updating your existing one. Several mods were removed or replaced in this update, and updating in place can leave the old jars behind in your `mods` folder, causing crashes or conflicts. To keep your worlds, copy your `saves` folder (and optionally `journeymap`, `options.txt`, etc.) from the old instance into the new one.

When loading an existing world, you'll get a warning that Extreme Reactors blocks and items are missing. It's both safe and intentional 👍 

**Note**: Thanks to [CleanroomMC](https://cleanroommc.com/), we're now running on a modern Java version. Java 25 is recommended (any Java 21+ LTS works), instead of the old Java 8 requirement. The included Cleanroom Relauncher mod handles switching Java versions for you, so most players won't need to do anything manually.

**Note**: If you've played other modpacks that use Cleanroom, the Relauncher may pick up a cached version from them instead of the one this pack needs. If the game fails to launch or uses the wrong Cleanroom version, close the game and delete (or back up) the `java` and `relauncher` folders in `%USERPROFILE%\.cleanroom` (Windows, e.g. `C:\Users\<username>\.cleanroom`) or `~/.cleanroom` (macOS/Linux). The next launch will download the correct version.

### ✔️ New Mods

  * [Aerial Affinity](https://www.curseforge.com/minecraft/mc-mods/aerial-affinity) (by [tfarecnim](https://www.curseforge.com/members/tfarecnim/projects))
  * [Alfheim Lighting Engine](https://www.curseforge.com/minecraft/mc-mods/alfheim-lighting-engine) (by [Desoroxxx](https://www.curseforge.com/members/Desoroxxx/projects))
  * [BloodMagic Meteors JEI  Support](https://www.curseforge.com/minecraft/mc-mods/bloodmagic-meteors-jei-support) (by [MeowmelMuku](https://www.curseforge.com/members/MeowmelMuku/projects))
  * [Chibi](https://www.curseforge.com/minecraft/mc-mods/chibi) (by [Rongmario](https://www.curseforge.com/members/Rongmario/projects))
  * [Cleanroom Relauncher](https://www.curseforge.com/minecraft/mc-mods/cleanroom-relauncher) (by [CleanroomMC](https://www.curseforge.com/members/CleanroomMC/projects))
  * [ConfigAnytime](https://www.curseforge.com/minecraft/mc-mods/configanytime) (by [CleanroomMC](https://www.curseforge.com/members/CleanroomMC/projects))
  * [CreativeCore](https://www.curseforge.com/minecraft/mc-mods/creativecore) (by [CreativeMD](https://www.curseforge.com/members/CreativeMD/projects))
  * [Forgelin-Continuous](https://www.curseforge.com/minecraft/mc-mods/forgelin-continuous) (by [ChAoS_UnItY_](https://www.curseforge.com/members/ChAoS_UnItY_/projects))
  * [Fugue](https://www.curseforge.com/minecraft/mc-mods/fugue) (by [kappa_maintainer](https://www.curseforge.com/members/kappa_maintainer/projects))
  * [Had Enough Items](https://www.curseforge.com/minecraft/mc-mods/had-enough-items) (by [CleanroomMC](https://www.curseforge.com/members/CleanroomMC/projects))
  * [LittleTiles](https://www.curseforge.com/minecraft/mc-mods/littletiles) (by [CreativeMD](https://www.curseforge.com/members/CreativeMD/projects))
  * [MixinBooter](https://www.curseforge.com/minecraft/mc-mods/mixin-booter) (by [CleanroomMC](https://www.curseforge.com/members/CleanroomMC/projects))
  * [MixinBootstrap](https://www.curseforge.com/minecraft/mc-mods/mixinbootstrap) (by [LX_Gaming](https://www.curseforge.com/members/LX_Gaming/projects))
  * [Mouse Tweaks Unofficial](https://www.curseforge.com/minecraft/mc-mods/mouse-tweaks-unofficial) (by [CleanroomMC](https://www.curseforge.com/members/CleanroomMC/projects))
  * [Naughthirium](https://www.curseforge.com/minecraft/mc-mods/naughthirium) (by [Rongmario](https://www.curseforge.com/members/Rongmario/projects))
  * [Nothirium](https://www.curseforge.com/minecraft/mc-mods/nothirium) (by [meldexun](https://www.curseforge.com/members/meldexun/projects))
  * [Red Core](https://www.curseforge.com/minecraft/mc-mods/red-core) (by [Desoroxxx](https://www.curseforge.com/members/Desoroxxx/projects))
  * [RenderLib](https://www.curseforge.com/minecraft/mc-mods/renderlib) (by [meldexun](https://www.curseforge.com/members/meldexun/projects))
  * [Scalar Legacy](https://www.curseforge.com/minecraft/mc-mods/scalar-legacy) (by [kappa_maintainer](https://www.curseforge.com/members/kappa_maintainer/projects))
  * [StellarCore](https://www.curseforge.com/minecraft/mc-mods/stellarcore) (by [Kasumi_Nova](https://www.curseforge.com/members/Kasumi_Nova/projects))
  * [Thaumcraft 6 Aspects for JEI](https://www.curseforge.com/minecraft/mc-mods/thaumcraft-6-aspects-for-jei) (by [zabi94](https://www.curseforge.com/members/zabi94/projects))
  * [Tinker's JEI](https://www.curseforge.com/minecraft/mc-mods/tinkers-jei) (by [possible_triangle](https://www.curseforge.com/members/possible_triangle/projects))
  * [Tips](https://www.curseforge.com/minecraft/mc-mods/tips) (by [DarkhaxDev](https://www.curseforge.com/members/DarkhaxDev/projects))
  * [Universal Tweaks](https://www.curseforge.com/minecraft/mc-mods/universal-tweaks) (by [ACGaming](https://www.curseforge.com/members/ACGaming/projects))
  * [VintageFix](https://www.curseforge.com/minecraft/mc-mods/vintagefix) (by [embeddedt](https://www.curseforge.com/members/embeddedt/projects))

### ❌ Removed Mods

  * [BetterFps](https://www.curseforge.com/minecraft/mc-mods/betterfps) (by [Guichaguri](https://www.curseforge.com/members/Guichaguri/projects))
  * [Extreme Reactors](https://www.curseforge.com/minecraft/mc-mods/extreme-reactors) (by [ZeroNoRyouki](https://www.curseforge.com/members/ZeroNoRyouki/projects))
  * [Foam​Fix](https://www.curseforge.com/minecraft/mc-mods/foamfix-optimization-mod) (by [asiekierka](https://www.curseforge.com/members/asiekierka/projects))
  * [Just Enough Items (JEI)](https://www.curseforge.com/minecraft/mc-mods/jei) (by [mezz](https://www.curseforge.com/members/mezz/projects))
  * [JustTheTips](https://www.curseforge.com/minecraft/mc-mods/justthetips) (by [DeflatedPickle](https://www.curseforge.com/members/DeflatedPickle/projects))
  * [Mouse Tweaks](https://www.curseforge.com/minecraft/mc-mods/mouse-tweaks) (by [YaLTeR](https://www.curseforge.com/members/YaLTeR/projects))
  * [OldJavaWarning](https://www.curseforge.com/minecraft/mc-mods/oldjavawarning) (by [DarkhaxDev](https://www.curseforge.com/members/DarkhaxDev/projects))
  * [Phosphor (Forge)](https://www.curseforge.com/minecraft/mc-mods/phosphor-forge) (by [JellySquid](https://www.curseforge.com/members/JellySquid/projects))
  * [SerializationIsBad](https://www.curseforge.com/minecraft/mc-mods/serializationisbad) (by [Dogboy21](https://www.curseforge.com/members/Dogboy21/projects))
  * [Shadowfacts' Forgelin](https://www.curseforge.com/minecraft/mc-mods/shadowfacts-forgelin) (by [ShadowfactsDev](https://www.curseforge.com/members/ShadowfactsDev/projects))
  * [VanillaFix](https://www.curseforge.com/minecraft/mc-mods/vanillafix) (by [Runemoro](https://www.curseforge.com/members/Runemoro/projects))
  * [ZeroCore 2](https://www.curseforge.com/minecraft/mc-mods/zerocore) (by [ZeroNoRyouki](https://www.curseforge.com/members/ZeroNoRyouki/projects))

### ✨ Improvements

- Ex Nihilo Ore Piece recipes are now reversible
  - You can use compacting drawers to make/unmake ore pieces
  - Highly recommend using locked compacting drawers for sieve setups for optimal tps performance
- Global Dynamo changes
  - Increased dynamo augment slots to 1/2/4/6/9 slots per tier respectfully
  - Increased crafting cost of many dynamo augments
  - As a whole, dynamos are significantly buffed and should have many viable early-to-mid power options
- Rebalanced Compression Dynamo and Combustion Generator Fuels (significantly buffed)
  - Reduced base power rate of Dynamo
  - Increased fuel efficiency of compression dynamo fuels and coolants
  - Increased crafting cost of the EnderIO Combustion Generator
  - Rebalanced eio combustion generator fuels to be the same as compression dynamo, but more efficient
  - Increase max power io of combustion generator
  - Change power scaling of combustion generator with capacitor level to be linear per level (level 3 cap = 3x power rate and total power)
  - Remove water from combustion generator coolants
- Buffed Magmatic Dynamos base output rate from 320 -> 800
- Rebalanced Numismatic Dynamo
  - Reduced base output rate from 640 -> 480
  - Buffed some fuels, both coins and gems should now be valid options for power
  - Buffed alloy based coins such as enderium
  - Buffed rarer metal coins such as platinum/iridium
  - Added some gem fuels
- Rebalanced Reactant Dynamo
  - Buffed "elemental" reactions fuel output by 200%
  - Reduced base output rate from 800 -> 480
- Industrial Foregoing biofuel and protein
  - Bioreactor increased base biofuel created from 100 to 125
  - Biofuel generator increased power generation from 160 to 4800 rf/t
  - Protein generator increased power generation from 160 to 6400 rf/t
  - Biofuel and protein generators has ~6x fuel efficiency of compression dynamo running biofuel/protein respectfully, but less rf/t
  - Increased crafting cost of biofuel generator
  - Added JEI info tabs about protein/biofuel reactors and generators
- Slime Dirt: Added renewable recipes for slime dirt variants
- Added JEI info tabs for thermal elemental materials pointing to dolls
- Lategame Mending Moss recipe in Thermal Arcane Ensorcellator
- Magical Wood Large Plate can now be automated
- Added Woven Silk recipe
- Added Iodine Capsule recipe
- Added Dissipation Charge recipe
- ModularMachinery requires blueprints again
- Remove Void Seeds' temporary recipe.
- Added Void Seed to Arcane Crafting Engine
- Added Essentia Buffer to Arcane Crafting Engine
- Clathrates can now be mined using the IF Laser Drill on certain planets
  - Destabilized Clathrate: Stormland biome
  - Energized Clathrate: Crystal Chasms biome
  - Resonant Clathrate: Alien Forest and Marsh biomes
- The Orbital Laser Drill is now much more effective at drilling certain rare metals and crystals (Including Rutile)
- Decreased Slime/Magma island spawn rate by 50%, in an effort to decrease lag
- Better JEI descriptions on several items, including Rutile Ore and Titanium Ingot
- Rock Crystal can now be processed in the EnderIO SAG Mill for a chance at bonus Celestial Crystals
- Added Crystal Sword recipe: infuse a Diamond Sword in the Astral Sorcery Starlight Infuser

### 🦟 Bugs Fixed

- Dilithium Ore shows up as material.dilithium.name
- Batteries show up as item.battery1.name
- Corrected Immersive Tech schematics [#2179](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2179/changes)
- Change EmberRoot Zoo Deer to drop Venison [#2184](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2184)
- Fix Immersive Engineering Conveyor Belt Redstone Recipes [#2183](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2183)
- Change Gourmet Patty recipes from Mustard Seed to Mustard Crop [#2182](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2182)
- _Actually_ Change Pork Rinds and Cracklins recipes [#2181](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2181)
- Fixed planet KELT-6a (dim 121) having incorrect biomes - It's now Alien Forest and Marsh as intended, and its Laser Drill ores match.
  - For the fix to take effect in existing worlds, you need to:
    - Remove the `advRocketry/planetDefs.xml` file (just that 1 file)
    - Join the world
    - Run the command `advRocketry planet delete 121`
- You can craft mekanism gas tanks with any tank instead of just the tank in the recipe [\#2228](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2228)

---

## 1.92

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.92.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.92.md)_

### ✔️ New Mods

- [Advanced Backups](https://www.curseforge.com/minecraft/mc-mods/advanced-backups) (by [HeatherWhite](https://www.curseforge.com/members/HeatherWhite/projects))
- [IC2 Patcher](https://www.curseforge.com/minecraft/mc-mods/ic2-patcher) (by [Kanzaji](https://www.curseforge.com/members/Kanzaji/projects))
- [XU2-Patcher](https://www.curseforge.com/minecraft/mc-mods/xu2-patcher) (by [Kanzaji](https://www.curseforge.com/members/Kanzaji/projects))

### ❌ Removed Mods

- [FTB Backups (Forge)](https://www.curseforge.com/minecraft/mc-mods/ftb-backups-forge) (by [FTB](https://www.curseforge.com/members/FTB/projects))
- [TexFix](https://www.curseforge.com/minecraft/mc-mods/texfix) (by [Speiger](https://www.curseforge.com/members/Speiger/projects))

### ✨ Improvements

- New main menu images!

### 🦟 Bugs Fixed

- Tinkers tools having the wrong color

---

## 1.91

Ha-harh! I bet you weren't expecting another update! 😄

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.91.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.91.md)_

### ✔️ New Mods

- [BisectHosting Server Integration Menu [FORGE]](https://www.curseforge.com/minecraft/mc-mods/bisecthosting-server-integration-menu-forge) (by [BisectHosting](https://www.curseforge.com/members/BisectHosting/projects))
- [Finite Gas](https://www.curseforge.com/minecraft/mc-mods/finite-gas) (by [HeatherWhite](https://www.curseforge.com/members/HeatherWhite/projects))
- [TexFix](https://www.curseforge.com/minecraft/mc-mods/texfix) (by [Speiger](https://www.curseforge.com/members/Speiger/projects))
- [VanillaFix](https://www.curseforge.com/minecraft/mc-mods/vanillafix) (by [Runemoro](https://www.curseforge.com/members/Runemoro/projects))

### 🦟 Bugs Fixed

- Fixed Advanced Generators being able to create infinite gas
- Pork rinds don't have pork [\#2180](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2180)

---

## 1.90h

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.90h.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.90h.md)_

**Fixed bugs**

- Crash on startup when using older java versions [\#2146](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2177)

**Improvements**

- Change inventory panel recipe to be friendlier to earlygame [\#2172](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2172) by ([ghatus0](https://github.com/ghatus0))
- Add bat spawn egg recipe to market [\#2164](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2164) by ([Risa-G](https://github.com/Risa-G))

---

## 1.90g

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.90g.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.90g.md)_

**Added mods**

- [SerializationIsBad](https://www.curseforge.com/minecraft/mc-mods/serializationisbad) (by [Dogboy21](https://www.curseforge.com/members/Dogboy21/projects))

**Removed mods**

- [JustTheTips](https://www.curseforge.com/minecraft/mc-mods/justthetips) (by [DeflatedPickle](https://www.curseforge.com/members/DeflatedPickle/projects)) (The files were removed from CurseForge)

**Fixed bugs**

- Fixed a security issue, by adding the mod SerializationIsBad [\#2146](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2146)
- Game crashes when you try to bucket Biomes O' Plenty poison [\#2143](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2143)
- Disable Cyclic fluid poison, to make BoPs the default one as it generates in world and causes crashes otherwise
- Replace Shifting Star in a few recipes that could be uncraftable on servers with Ender Stars

**Improvements**

- Made Ender Stars a bit harder to craft, matching Shifting Star slightly

---

## 1.90f

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.90f.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.90f.md)_

**Fixed bugs**

- Revert "Update Creative.zs" - Gas Tank gas names [\#2128](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2128) ([Discomanco](https://github.com/Discomanco))
- remove emtpy ER entries [\#2126](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2126) ([MorganSimic](https://github.com/MorganSimic))
- Undoing of updated JAOPCA [\#2125](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2125) ([Discomanco](https://github.com/Discomanco))
- More leftovers from JAOPCA [\#2129](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2129) ([Discomanco](https://github.com/Discomanco))

---

## 1.90

_... and 1.90a, 1.90b, 1.90c, 1.90d and 1.90e_

_Forge-1.12.2-14.23.5.2860_ | _[Modlist](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/modlist_1.90.md)_ | _[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.90.md)_

This is a major update! While you can apply this update to your existing worlds, we highly recommend starting afresh to get the absolute best gaming experience.

**Heads up**: if you do decide to update your current world, remember to clear out your Dank Null. This update will wipe its contents, and we wouldn't want you to lose all your cobble!

Remember to run the commands for updating quests after updating:

`/bq_admin default load`
`/bqs_loot default load`

**New Mods**

- [Ender IO Endergy](https://www.curseforge.com/minecraft/mc-mods/ender-io-endergy) (by [tterrag1098](https://www.curseforge.com/members/tterrag1098/projects))
- [Framed Compacting Drawers](https://www.curseforge.com/minecraft/mc-mods/framed-compacting-drawers) (by [Eutro](https://www.curseforge.com/members/Eutro/projects))
- [LagGoggles](https://www.curseforge.com/minecraft/mc-mods/laggoggles) (by [Terminator_NL](https://www.curseforge.com/members/Terminator_NL/projects))
- [spark](https://www.curseforge.com/minecraft/mc-mods/spark) (by [Iucko](https://www.curseforge.com/members/Iucko/projects))

**Removed Mods**

- [Animania Base](https://www.curseforge.com/minecraft/mc-mods/animania) (by [Purplicious*Cow*](https://www.curseforge.com/members/Purplicious_Cow_/projects))
- [Just Enough Reactors](https://www.curseforge.com/minecraft/mc-mods/just-enough-reactors) (by [BrainStone](https://www.curseforge.com/members/BrainStone/projects))
- [Extreme Reactors](https://legacy.curseforge.com/minecraft/mc-mods/extreme-reactors) (by [ZeroNoRyouki](https://legacy.curseforge.com/members/zeronoryouki/projects)) to be removed - everything disabled for now.

**Improvements**

- Remove all function from Extreme Reactors, temporary conversion recipes added.
- Note added to Unbreakable Graphite Rods about repaired Graphite Rods
- Skullfire Sword recipe altered
- Mekanism energy rebalance
- Environmental Tech energy rebalance
- Upgradable EnderIO Simple Machines
- Set Stellar tools mining level to 11 - Now equal to Supremium, Terrasteel and Atomic Disassembler
- Disable Advanced Generator gas intake due to unfixed bugs
- Re-enable the limited Prism whitelist
- Remove Redstone and Glowstone melting in Melter
- Enabled Stone melting in Melter
- Cheaper recipes for Flux Gate and Fluid Gate
- Cheaper recipes for RFTools Elevator and Screen Controller
- Removed oreDict from Adv Rocketry Iron and Steel rods
- Add Industrial Foregoing Biofuel as Compression Dynamo fuel
- Add Pig Iron to Advanced Metallurgic Fabricator
- Add Knightslime to Advanced Metallurgic Fabricator
- Streamline Spice of Life: Carrot Edition food amounts - by lekutree
- Unify all fluid cells to use Lapis
- Rainbow Gen recipe slightly cheaper
- Bees Wax unification
- Improve Marble chiseling into 3 Chisel categories: Astral Sorcery & Unlimited Chisel Works, Chisel & Quark, Sooty Marble

**Fixed bugs**

- Lapotron Crystals can't have 0 charge in its recipes
- Rock Crystal Swords are broken in its recipes
- Rock Crystals are broken in various recipes
- EnderIO upgrade recycling fixed
- Fairies disabled due to crashing on AMD GPUs
- Fixed Ultimate Tanks had to be placed to work for the Black Hole Tank
- Removed invalid combs in JEI
- Fix Electric Jetpack recipe
- Fix Nether Ores mining level
- Remove AE2 Seeds from Phytogenic Insulator, never worked properly
- Fix AR Fuel usage
- Some gas names has changed, fix Gas Tank Trophy
- Remove stray Uranium Plate recipes
- Hide ImmersiveTech new creative items
- Remove unwanted Dusts from Integrated Dynamics Squeezers

---

## 1.86

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.86.md)_ | _Using Forge-1.12.2-14.23.5.2860_

**Fixed bugs:**

- Unable to craft items requiring IC2 Energy Crystals and Nanosuit Boots [\#2055](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2055)
- Look for different output on ping to support ipv6 [\#2057](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2057) ([Meryl](https://github.com/Meryl))
- Advanced Rocketry/ JEI worldgen lead me astray [\#2058](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2058)
- Unable to craft Blood Magic runes of sacrifice [\#2056](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2056)

---

## 1.85

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.85.md)_ | _Using Forge-1.12.2-14.23.5.2860_

**Fixed bugs:**

- Fix missing Petal recipes [\#2050](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2050) ([Kanzaji](https://github.com/Kanzaji))

---

## 1.84

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.84.md)_ | _Using Forge-1.12.2-14.23.5.2860_

An awesome amount of improvements have been made by [Krutoy242](https://github.com/Krutoy242) for this update, a massive thanks goes out to him :D

I highly recommend that you have a look through the changes in these links:

- [Extended Fixes & Improvements](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1926)
- [Bee Rework](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1927)
    - _Due to changes during development, all colored honey/combs in existing worlds will become either invalid or new custom ones. Sorry for the inconvenience._

### Added Mods

- [B.A.S.E](https://www.curseforge.com/minecraft/mc-mods/base) (by [lanse505](https://www.curseforge.com/members/lanse505/projects))
- [ContentTweaker](https://www.curseforge.com/minecraft/mc-mods/contenttweaker) (by [Jaredlll08](https://www.curseforge.com/members/Jaredlll08/projects))
- [ExtraCells2 - SamLam140330's Fork](https://www.curseforge.com/minecraft/mc-mods/extra-cells-2-samlam140330s-fork) (by [SamLam140330](https://www.curseforge.com/members/SamLam140330/projects))
- [Give Me Back My HP](https://www.curseforge.com/minecraft/mc-mods/give-me-back-my-hp) (by [phantamanta44](https://www.curseforge.com/members/phantamanta44/projects))
- [Immersive Technology](https://www.curseforge.com/minecraft/mc-mods/mct-immersive-technology) (by [tgstyle0](https://www.curseforge.com/members/tgstyle0/projects))

### Removed Mods

- [Chunk-Pregenerator](https://www.curseforge.com/minecraft/mc-mods/chunkpregenerator) (by [Speiger](https://www.curseforge.com/members/Speiger/projects))
- [ExtraCells2](https://www.curseforge.com/minecraft/mc-mods/extracells2) (by [Forge_User_54797008](https://www.curseforge.com/members/Forge_User_54797008/projects))
- [Immersive Tech](https://www.curseforge.com/minecraft/mc-mods/immersive-tech) (by [Forge_User_11180423](https://www.curseforge.com/members/Forge_User_11180423/projects))

**Implemented enhancements:**

- update immersive tech to a supported fork [\#2012](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2012)
- Update ExtraCells 2 to a more up to date fork. [\#1997](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1997)
- \[Suggestion\] A simple mod to fix a certain issue with max life. [\#1996](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1996)
- \[Suggestion\] Add Alumite to the Advanced Metallurgic Fabricator? [\#1995](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1995)
- Make Animania Salt useable in the NC Melter [\#1946](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1946)
- Fix for Quark chiseled bricks being uncraftable [\#2004](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2004) ([Hypermoron](https://github.com/Hypermoron))
- Spice of Life blacklist additions [\#2000](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2000) ([AppleSaws](https://github.com/AppleSaws))
- Allow all salts to be used with the NuclearCraft Melter [\#1986](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1986) ([Discomanco](https://github.com/Discomanco))
- Added Oxygen to the Fluid Dict Coverter [\#1985](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1985) ([Discomanco](https://github.com/Discomanco))
- Update Forestry.zs [\#1979](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1979) ([Discomanco](https://github.com/Discomanco))
- Blacklist AS from Sack of Holding [\#2023](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2023) ([Discomanco](https://github.com/Discomanco))
- Immersive Technology Schematics update [\#2018](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2018) ([Srdjan-V](https://github.com/Srdjan-V))
- Fix JEI and Creative Tank replacement [\#2014](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2014) ([Discomanco](https://github.com/Discomanco))
- Non-mod changes from V2 [\#2013](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/2013) ([Discomanco](https://github.com/Discomanco))
- 🐝 Bee rework [\#1927](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1927) ([Krutoy242](https://github.com/Krutoy242))
- "Extended" fixes and improvements [\#1926](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1926) ([Krutoy242](https://github.com/Krutoy242))

**Fixed bugs:**

- ServerStartLinux.sh hangs on ping inside of check_connection [\#1942](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1942)
- Advanced Rocketry Crash upon loading hot planets \(probably\) [\#2047](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/2047)
- Modular Machinery Machine Controller Recipe Has Wrong Description For Circuit Boards [\#1989](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1989)
- Advanced Rocketry server crash when loading chunks on custom planets [\#1973](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1973)
- Fluid Dictionary Converter doesn't understand Oxygen [\#1966](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1966)
- Forestry Carpenter only accepts regulary oak logs to make impregnated sticks? [\#1964](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1964)

---

## 1.83

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.83.md)_ | _Using Forge-1.12.2-14.23.5.2855_

**Notes**:

- To fix the issue with Jungles not generating, we've had to make a change to biomes.
  Going forward worldgen should be more interesting and diverse.
  As a side-effect ugly chunk borders will generate between old and new chunks.
- Please run the command `/bq_admin default load` to get the latest quest updates.
- This update has registry changes. You may be prompted when joining an old world, that the `integrateddynamics:meneglin` biome and several Advanced Rocketry buckets have been removed - It's fine, you can safely continue.

**Improvements/Changes**

- \[Suggestion\] Disable Cyclic's Sprinkler Animation to increase performance [\#1929](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1929)
- Official Docker images please! [\#1902](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1902)
- Quests: 2 New Quests for getting started (Credit [tweelix](https://github.com/tweelix))
- Server: The ServerStart files have been updated to reflect Forge's change in jar name.

**Bug Fixes**

- "Conveyor Belt" from Cyclic seems to need the wrong dye colour. [\#1870](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1870)
- Actually Additions: Recipe conflict, Empowered Enori Crystal and Spawner Shards - 1.82a [\#1846](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1846)
- Advanced Rocketry Electrolyser [\#1836](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1836)
- Advanced Rocketry links broken in quest book \(404\) [\#1925](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1925)
- \[Bug\] \(COFH\) Flat Bedrock having 2 layers of bedrock bug AS Rituals in the nether and possibility other dimensions \(and mods\) [\#1899](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1899)
- \[Bug\] Big Reactors' Reactor don't accept Block of Uranium \(IE\) [\#1924](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1924)
- Can't craft OpenComputers Diamond Nuggets normally [\#1865](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1865)
- Coal Duplication Glitch [\#1878](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1878)
- Cyclic Auto Crafter Dupe [\#1506](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1506)
- Cyclic experience pylon exploit, dupe exp [\#1850](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1850)
- Disabled Cyclic inventory swapping
- Dragon breeding not working [\#1585](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1585)
- Duplication Bug Using CarryOn + Unpackagers [\#1934](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1934)
- IE Crusher Taking Ages To Crush Things [\#1841](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1841)
- Issue with current server files \(New ones are sorta out\) [\#1909](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1909)
- Issue with /Dank/Null version 1.7.91 [\#1619](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1619)
- Jungles don't generate [\#1895](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1895)
- Mining Levels seem to be broken. [\#1835](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1835)
- Nether ores explode with new Netherending Ores config [\#1856](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1856)
- Precision sawmill creates sawdust from different mods depending on recipe [\#1901](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1901)
- Server crashing with SFX Block [\#1886](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1886)
- Smokey Quartz Block and Black Quartz Block Recipe Conflict [\#1834](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1834)
- Solcarrot's foodlist desync, cant get more health, eaten food resets \(Remove Hunger Persistence\) [\#1724](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1724)
- Unable to copy Omni-Directional Connector group to another connector. [\#1908](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1908)
- Unable to craft Black Paper from EnderIO [\#1905](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1905)
- You can get 3 white wool and 3 oak wood planks from 1 leather and 1 red wool. [\#1898](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1898)

**Mod Removals**

- Hunger Persistance (Bug with Spice of Life: Carrot Edition)
- JEI Block Drops (Not great for load times)

## 1.82 (+1.82a)

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.82.txt)_ | _Using Forge-1.12.2-14.23.5.2847_

**New Mod Interactions**

- Added chiseling of Alabaster and SonarCore's blocks
- Added Draconic Evolution tablet to Akashic Tome
- Advanced Generators Turbine now accept twice as many fuels. See Turbine Controller's Tooltip for the list
- A lot of new drops for IC2 Scrapboxes
- Blacklist Unobtainable Foods from Spice of Life: Carrot Edition [\#1811](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1811)
- Buff Thermal Dynamics Fluxducts [\#1747](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1747)
- Can't make some ground meats in the pulverizer [\#1801](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1801)
- IC2 Crushed Uranium doesn't have a furnace recipe [\#1804](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1804)
- IC2 Macerator can't make charcoal dust [\#1805](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1805)
- Industrial Foregoing drill no longer outputs incorrect ores (BoP Amber for example)
- JEI: Disabled hiding of a ton of items. Performance may be affected when looking at pages with many flowing fluids.
- Morphing Tool Additions [\#1803](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1803)
- Nether quartz dust clean-up [\#1701](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1701)
- New drops for Ball Of Fur _(see "Drops from Ball Of Fur" in JEI)_
- +5 Thermal Expansion Coolants (for Mediator and Dynamo)
- Quark: Disabled the config that allows Pistons to move tile entities
- Twilight Forest Hills now generates ore stalactites: Prosperity, Mithril, Thorium, Boron, Lithium, Magnesium
- Ultimate Tier Installer JEI description [\#1780](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1780)
- Use for TiCon's Slimy Dirt [\#1710](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1710)
- New ore deposits for the Immersive Engineering Excavator
    - Nuclear Craft's vein
    - Osmium vein
        - _(Core Sample texture can be glitched)_
- Added recycling for:
    - 6 Quark Crystals
    - Mystical Agriculture Water Cans
    - Myrmex Resin and Cocoons (output TE Resin)
    - Slime Vines, Grass and Saplings
    - Minotaur Axes
    - Twilight Forest blocks (see NuclearCraft Rock Crusher in JEI)
    - Vanilla Arrows
- Orechid from Botania
    - -Yellorite Ore
    - +NuclearCraft Ores
    - +Prosperity Ore

**Changes**

- Advanced Rocketry Crystallizer now can grow Astral Sorcery Crystals and Gems
- Advanced Rocketry Tank way cheaper (From plates instead of sheets)
- Blood Tanks remake: Now crafted on Blood Altair (2M essence for tier 16)
- Blue and Purple liquid slime now can be cast on Table or Basin
- Cheaper Extra Utilities Wireless Transmitter and Battery
- Extended Crafting Automation Table no longer requires Crystaltine
- Fixed 4->2 planks for Garden Cloche in Advanced Thermionic Fabricator
- Harder Integrated Dynamics Omnidirectional Connector (now require Ender Chest)
- New Insanium recipe in Quantum Compressor
- New recipes for Quark Chests
- Random Things Igniter now requires fire dragon blood to craft
- S'More ingredients (now able to make S'Mores without NC machines)
- Simplify Ender IO Niard recipe (simple components instead of EIO machine case)
- Sonar Core's decorative blocks can now use any oredictionaried dye
- Thermal Expansion Ducts now can be made in many different machines (low-tier machines require more liquid)
- Vanilla Hopper now uses any chest in the recipe (not only vanilla one)
- The following can now be cleared for liquid:
    - Cyclic Tanks
    - Extra Utilities Drums
    - Thermal Expansion Tanks and Reservoirs
- Advanced Rocketry machines now work about 2-20x times faster, new compat recipes for:
    - Electrolyser
    - Electric Arc Furnace
    - Cutting Machine
    - Chemical Reactor
- Log cutting rework:
    - All the machines can cut all the logs now
    - Some have different output amount
    - Pulp is always the same
    - Some modded plank recipes can reappear (like Giant Log -> 64 Planks)
- New compat recipes for:
    - Black Quartz
    - Sky Stone Dust
    - Nano Glowstone
    - Energy Crystal
    - Nuclear Craft's HSLA
    - End Stone Dust

**Bug Fixes**

- \[1.81a\] Creative Power Cell next to Cyclic Pattern Replicated crashes instance [\#1782](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1782)
- \[1.81a\] Unconfigured Cyclic Pattern Replicator crash and world corrupt [\#1783](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1783)
- Block cutting machine from IC2 gives wrong block. [\#1611](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1611)
- Charged certus quartz ore gives regular certus quartz [\#1795](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1795)
- Copper, titanium and iridium duplication [\#1774](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1774)
- Cyclic Fluid Collector / Lava Dupe [\#1433](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1433)
- Digital miner requires non NBT affected advanced computer [\#1784](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1784)
- Electric Arc Furnace steel recipe produces wrong type of steel ingot [\#1786](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1786)
- Empty Heart Canister \(Cyclic\) still craftable [\#1810](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1810)
- Ender IO: Can craft Antenna Extension for Block, that you can't craft - 1.81a [\#1789](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1789)
- EnvironmentalTech: Removed Aluminium Ore as a possible output from the Tier 6 Void Ore Miner
- ExtraCells2 1024k and 4096k Fluid Storage Cells not working properly \(Removed recipes\) [\#1740](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1740)
- Extra Cells 2 Gas cells not working correctly - wrong capacity [\#1457](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1457)
- Incorrect Unbreakable Wand got from loot chests [\#1798](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1798)
- Minecraft crash when i use a piston to push a Razor Wire [\#1775](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1775)
- Multiple food items don't have a recipe [\#1779](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1779)
- Nether Aluminum Ore yielding Bauxite Ore in Mek Energized Smelter [\#1751](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1751)
- Remove Cyclic Hydrator & Dehydrator - Remove Lava recipe from Melter [\#1743](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1743)
- RFTools Spawner Blue Slime Config Incorrect [\#1808](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1808)
- Sheetmetal Chute from IE broken [\#1509](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1509)
- [Fixed in 1.82a] [Smokey Quartz Block and Black Quartz Block Recipe Conflict](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1834)
- Thermal Expansion Steam Dynamo - Steam input limited to 2000mb/s [\#1745](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1745)
- [Fixed in 1.82a] [Mining Levels seem to be broken.](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1835)

**Mod additions**

- EnderTweaker
- Integrated NBT [\#1822](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1822)
- Extra Bit Manipulation [#1758](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1758)

**Mod removals**

- Item Filters (Added during a test, forgot to remove it)

## 1.81a

_Remember to use the command `/bq_admin default load` when updating_

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.81a.txt)_ | _Using Forge-1.12.2-14.23.5.2847_

**Bug fixes**

- Unable to craft Copper Solenoid E2:E Version 1.81 [\#1730](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1730)
- Enigmatica 2 Expert Server 1.81 - Forge Universal missing [\#1729](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1729)
- Modular Machine block "Machine Gearbox" doesn't craft [\#1728](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1728)

## 1.81

_Remember to use the command `/bq_admin default load` when updating_

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.81.txt)_ | _Using Forge-1.12.2-14.23.5.2847_

**Changes**

- AdvancedRocketry: Increased machine energy consumption a lot more, since they're near the endgame.
- Animania: Buffed the Hamster Wheel. A lot.
- Animus: Increased cost of the Khopesh
- AppliedEnergistics: Lapis Dust can now be made in the Grinder
- EnderIO: Buffed Lava Heat Exchanger.
- EnderIO: Increased machine energy consumption a lot, to match their speed and tier.
- IndustrialForegoing: Belt recipes now accept any Rubber
- Industrial Foregoing; Infinity Drill: Increased the mining area.
- Industrial Foregoing; Infinity Drill: Made the energy requirements a bit more gradual. It's still pretty insane
- JEI: Un-hidden a bunch of useful stuff, such as IC2 Universal Fluid Cells
- Quark: Compass and Clock fixes have been turned off, they are now as vanilla intended them to be - slightly useless. This was turned off as it caused bug [#1664](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1664).
- RFTools: Infuser now uses a lot more power.
- RFTools: Matter Beamer / Spawner now use a lot more power, but can hold more matter and send more blocks.
- ThermalExpansion: Buffed Thermal Expansion Dynamo RF/t. Amount of RF produced by fuel is unchanged.
- ThermalExpansion: Buffed Thermal Expansion Energy Cells, both capacity and I/O

**Bug Fixes**

- Basic Machine Casing Cannot Be Replicated With UU Matter [\#1705](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1705)
- Black Hole Tank Duplication Glitch with Cyclic Piston Scepter [\#1644](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1644)
- Can't insert Clock nor Compass into Induction Smelter [\#1664](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1664)
- Capability adapter & Quantum Ring do not have alternative recipes if channels are disabled. [\#1662](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1662)
- Crash on destroying HV wire with rainbow cannon from Cyclic [\#1721](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1721)
- Crash on rendering information of item conduit from EnderIO [\#1706](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1706)
- EnderIO Soul Vial does not respect default config blacklist [\#1651](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1651)
- Fix Broken Cutting Machine Recipes (Credit Ssyl)
- Fixed incorrect biomes on Advanced Rocketry planets
- Fixed Mekanism Cardboard working on blocks on the blacklist
- Fixed Mooshroom spawn egg in Market
- Forestry Logs cannot be cut in Mekanism sawmill or Nuclearcraft Manufactory [\#1674](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1674)
- Item Placeholder in Epic tier reward: Resonant Exchanger [\#1665](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1665)
- Mass Fabricator quest corrections [\#1648](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1648)
- Missing IE Crusher Recipies [\#1711](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1711)
- Molten Salt Reactor Configs are weird/not really useable [\#1690](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1690)
- Remove some unobtainable items from oredicts [\#1702](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1702)
- Spellbound Cloth not reusable [\#1697](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1697)
- Thermal Expansion Compactor/Sequential Fabricator Quest Icons are Switched [\#1663](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1663)
- Thermal Expansion Sawmill doesn't make sticks [\#1647](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1647)
- Universal Fluid Cell [\#1649](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1649)
- Water Source blocks as well as Clay blocks being generated on its own? [\#1655](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1655)

**Added Mods**

- [IC2 Tweaker](https://www.curseforge.com/minecraft/mc-mods/ic2-tweaker)
- AttributeFix [\#1686](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1686)

## 1.80

_Remember to use the command `/bq_admin default load` when updating_

_Using Forge-1.12.2-14.23.5.2847_

_[Mod Updates](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.80.txt)_

**Changes**

- BoP ores should have a tooltip saying they don't generate [\#1616](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1616)
- Creative Block Exchanger: Exchanger in recipe swapped with Exchanging Gadget [\#1596](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1596)
- Sink Harder Recipe [\#1594](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1594)
- Harder Emerald Dank Null Recipe [\#1587](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1587)
- \[Suggestion\] Upgrade Flux Network to 4.x [\#1630](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1630)

**Mod Removals**

- Fullscreen Windowed (Borderless) [#1639](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1639)
- Exchangers _Outclassed by Building Gadgets, sorry :(_

**Bug Fixes**

- Bucket duping/infinite iron with poison bucket recipe. [\#1641](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1641)
- Energized Smelter produces IC2 ingots [\#1640](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1640)
- Strange Fullscreen with certain characters [\#1639](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1639)
- Misprinted quest name for quest ID \# 21 [\#1636](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1636)
- Enderman chunks are enabled without any use/need an information tab [\#1629](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1629)
- Extra Utilities 2 UU matter tooltip [\#1625](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1625)
- Starlight crafting enginge schematic \(schematica\) is broken [\#1624](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1624)
- Recipes missing OreDictionary options [\#1623](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1623)
- PSI bar over screen [\#1618](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1618)
- NuclearCraft Graphite Can't be made in some Crushers [\#1608](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1608)
- Thaumcraft Smelting Bonus fix is not applied [\#1604](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1604)
- Creating Hydrated Coal dust \(IC2 component\) with a Thermal Expansion Reservoir succeeds but deletes the reservoir [\#1591](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1591)
- Issue crafting block [\#1590](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1590)
- PlusTiC's Brown Magic tool trait desyncs player state when going between dimensions. [\#1494](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1494)

## 1.79a

_Using Forge-1.12.2-14.23.5.2847_

_[Mod List](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.79a.txt)_

**Changes**

- Only bugfixes, see [1.79](#1.79) for changes.

**Mod Removals**

- Fullscreen Windowed (Borderless) [#1639](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1639)

**Bug Fixes**

- Downgraded DankNull to fix a bug with items looking invisible inside the DankNull
- Extra Utilities 2 UU matter tooltip [\#1625](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1625)
- PSI bar over screen [\#1618](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1618)

## 1.79

_Using Forge-1.12.2-14.23.5.2847_

_[Mod List](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.79.txt)_

**Changes**

- Actually Additions: NuclearCraft ores for the Laser [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Akashic Tome: Updated books (3 new) [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Cyclic: Harder recipes for explosion proof glass [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Ender IO: Capacity of Capacitor Banks buffed [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Ender IO: Easier Crafter and Power Monitor recipes [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Ender IO: Solar Panel RF/t buffed [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Farming for Blockheads: Rustic seeds and saplings in Market [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Immersive Engineering: Additional Crusher recipes [(Credit SSyl)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1602)
- Industrial Foregoing: Easier Ore Dictionary machine recipes [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- NuclearCraft: Changed recipe of basic battery, was using Elite Plating, changed to basic. [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- NuclearCraft: Disabled smelting of unused EnderIO alloys [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Nuclearcraft: Solar Panels RF/t buffed [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- RFTools: A ton of new mobs can now be spawned with the Spawner [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- RFTools: Coal Generator buffed [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- RFTools Dimensions: Removed Flat Colored Blocks. Added a bunch of new mod based materials. [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Spice of Life: Carrot Edition: Increased the amount of hearts that can be obtained [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Tinkers Construct: Added Blood Sling recipe [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Tooltips: Items that can be replicated using UU-matter now show it in their tooltip. [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)

**Bug Fixes**

- BiomesOPlenty: BoP Dirt types are now oredicted to vanilla dirt, so they can be used interchangeably [(Credit Krutoy24)](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1577)
- Issue with the advanced metallurgic fabricator and Plustic centrifuge [\#1605](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1605)
- Cobalt Ore in Macerator from IC2 outputs Crushed Ardite Ore. [\#1599](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1599)
- Integrated Dynamics Mechanical Squeezer recipe does not work [\#1558](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1558)
- Crash on server when using Nature's Compass [\#1416](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1416)

## 1.78

_Remember to use the command `/bq_admin default load` when updating_

_Using Forge-1.12.2-14.23.5.2847_

_[Mod List](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/blob/master/changelogs/CHANGELOG_MODS_1.78.txt)_

**Changes**

- Industrial Foregoing: Blackhole Talisman is no longer consumed when crafting Black Hole Tanks/Units
- Removed Knightslime Armor, as it was never intended to be in the pack.
- DankNull: Removed the Docking Station, as it could be used as storage, which was unintended. It's intended as a container you carry with you for convenience.
- Personal Nano Bot Beacon is overpowered [\#1584](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1584)
- Advanced Rocketry gas charge pad quest describtion [\#1567](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1567)
- Additional Recipes for making IC2 Casings [\#1556](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1556)

**Bug Fixes**

- Tinkers' Compliment's High Oven gives 2.5x ore easily early game (Removed High Oven) [\#1582](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1582)
- Quest URL for Thermal Evaporation Plant is outdated [\#1572](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1572)
- Integrated Dynamics Mechanical Squeezer recipe does not work [\#1558](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1558)
- JAOPCA cobalt and ardite ore dusts don't properly compact in compacting drawers [\#1497](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1497)
- Dank Null doesn't get contained in your gravestone when you die [\#1427](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1427)

**Removed Mods**

- Aurora (Can cause issues on servers because of port binding) [\#1576](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1576)

## 1.77

**Changes**

- Exchanged Super Sound Muffler with Super Sound Muffler: Revived
- Set NuclearCraft RF to EU conversion to 4:1, disabling infinite looping (Discomanco)
- Removed the IC2 Thermal Centrifuge recipe Slag -> Pulverized Coal, as it could be used for duping
- IE's metal rod recipes are very weird [\#1534](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1534) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- EnderIO decoration blocks far too expensive [\#1531](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1531) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Add the mod Aurora \(Guide mod for FTB Utilities\) [\#1529](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1529) [[Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Mod)]
- creating frog/foxhound mobcap and adding frog egg to market [\#1540](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1540) ([xavkno](https://github.com/xavkno))
- Cleaned up Astral Sorcery amulet enchantment config [\#1520](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1520) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)](<[MorganSimic](https://github.com/MorganSimic)>)
- Recipes enhancements I come up with after enjoying this pack [\#1516](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1516) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)](<[Lgmrszd](https://github.com/Lgmrszd)>)
- Fix duplicate Squeezer / Fermenter recipes [\#1515](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1515) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)](<[Lgmrszd](https://github.com/Lgmrszd)>)
- New Schematics [\#1511](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1511) ([Discomanco](https://github.com/Discomanco))
- \(Re-\)Add Storage Scanner to Early Game [\#1508](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1508) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)](<[Discomanco](https://github.com/Discomanco)>)
- Disabled insertion of items into Dank Null through the Docking Station. [\#1504](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1504) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)](<[xavkno](https://github.com/xavkno)>)

**Fixes bugs**

- Alabaster missing [\#1548](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1548) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Ice and Fire achievement not obtainable [\#1545](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1545) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Some Quark Mobs Cannot Despawn \(Changed their spawns, made their spawn eggs available through the Market\) [\#1535](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1535) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)]
- 16384k Storage Cell recipe uses diamonds instead of diamond chests [\#1532](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1532) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Duping using the Combiner [\#1530](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1530) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Can't craft Opaque Dense/Vacuum Itemducts [\#1526](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1526) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Basic Fluiducts have a normal recipe [\#1525](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1525) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Forestry Farm quest should link to the Gamepedia wiki, not ftbwiki [\#1524](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1524) [[Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Quest)]
- The Squeezer has multiple recipes for the same items, giving different amounts [\#1522](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1522) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Macerator should be able to process all the same ores that other mods can [\#1521](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1521) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Ore Excavation / Storage Drawers [\#1512](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1512)
- Cheap Pizza [\#1475](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1475)

## [1.76a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.76a)

**Fixes bugs**

- Rare Crash on entering world. Downgraded LootTweaker to fix the issue.

## [1.76](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.76)

**Changes**

- Is now possible to disable channels on AE2 [\#1495](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1495) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)] (Credit [thakyZ](https://github.com/thakyZ))

**Fixed bugs**

- Better Questing Party Not "Working" [\#1483](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1483)
- \[Crash\] Calling some Plethora-added peripherals methods from OpenComputers [\#1479](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1479)
- Different behaviors when crushing/pulverising Charged Certus Quartz [\#1492](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1492) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)]
- No way to get Pams Tomatillo or Juniper Berries [\#1491](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1491) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)]
- Tinkers construct - Star metal [\#1489](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1489) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)]
- duplication of Black Quartz. [\#1478](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1478) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Journeymap waypoint labels no longer visible [\#1458](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1458)
- Duplication bug \(Dark Armor\) [\#1386](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1386)

## [1.75](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.75)

_You do not have to use the command `/bq_admin default load` when updating to 1.75_

**Changes**

- Decreased JEI Block Drops precision, to speed up loading times a bit. Maybe. Hopefully.
- OpenComputers' blocks can no longer be carried with CarryOn.

**Fixed bugs**

- Journeymap waypoint labels no longer visible [\#1458](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1458)
- Creative Powercell uncraftable [\#1473](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1473) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Forestry CircuitBoard Bug [\#1471](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1471) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Cockatrice Scepter is Uncraftable [\#1469](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1469) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- OpenComputers Block Dupe [\#1464](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1464) [[Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Config)]
- Vulpes Library Elite Motor Uncraftable [\#1459](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1459) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]

## [1.74](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.74)

**Changes**

- Removed Steel Armor from Tinkers Complement

**Fixed bugs**

- Server crash with Nature's Compass
- Wireless crafting terminal search bar clears when typing "b" [\#1388](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1388)
- Ultimate Stew Recipe - Grapes not oredict'd [\#1454](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1454) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Creative Block Exchanger Recipe Issues - Credit TheShadoWZYE [\#1453](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1453) [[Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Script)]
- Apatite Duplication Exploit in 1.67 [\#1398](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1398)

## [1.73](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.73)

**Changes**

- Re-enabled SmallPropertyStorage in FoamFix, potentially reducing RAM usage by 300-500MB [\#1451](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1451) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Client crash when using Crescent Hammer on EnderIO Painting Machine [\#1446](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1446)
- Moving an Iron dropper with a piston crashes games / servers [\#1438](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1438)
- I&F ash block to coal coke recipe conflict [\#1434](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1434) [[Marker: Recipe](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Recipe)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Crashes with dank/null [\#1432](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1432) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Disconnect after updating from 1.71 to 1.72a [\#1431](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1431) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Crash on viewing Recipe via p445sw0rds Library [\#1429](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1429) [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Changed behaviour for Manufactory/Silicon Ingot [\#1423](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1423) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Cannot craft Slimey Generator [\#1385](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1385) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Confirmation Needed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Confirmation%20Needed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Blue Slime not accessible [\#1424](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1424) [[Status: Confirmation Needed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Confirmation%20Needed)]

## [1.72b](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.72b)

**Fixed bugs**

- IE village buildings have steel tools as loot [\#1428](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1428) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Dank/Null Client Crash [\#1426](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1426) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Tinkers' Construct slimes do not spawn [\#1407](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1407) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Halloween Event Crash? [\#1402](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1402) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

**Closed issues:**

- ConcurrentModificationException in p455w0rds-Library [\#1425](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1425) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)]

## [1.72a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.72a)

**Changes**

- NuclearCraft Ingot Former has a very limited set of recipes. [\#1408](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1408) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Needs Testing](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Needs%20Testing)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Add missing ingots/bricks to ingot former [\#1419](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1419) [[Status: Needs Testing](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Needs%20Testing)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)](<[pjc21](https://github.com/pjc21)>)

**Fixed bugs**

- Draconium Armour requires too much RF to craft [\#1420](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1420) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

## [1.72](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.72)

**Changes**

- Re-add Dank Null [\#1415](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1415) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Problems crafting Creative Builder's Wand [\#1399](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1399) [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Draconic Armour wont craft [\#1391](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1391) [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Unable to craft creative builders wand [\#1043](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1043) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

**Merged pull requests:**

- Fix \#1403 by using Enchantment Bracket Handler [\#1406](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1406) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))

## [1.71](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.71)

**Fixed bugs**

- FoamFix Startup Crash [\#1384](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1384) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.70c](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.70c)

**Closed issues:**

- Unknown crash, issue has been deleted.

## [1.70b](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.70b)

**Fixed bugs**

- After 1.70 update, now creating Mekanism steel instead of Thermal [\#1378](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1378) [[Priority: Critical](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Critical)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.70a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.70a)

**Changes**

- Disabled Mekanism WalkieTalkie Server [\#1347](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1347) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Removed Modular Diversity [\#1343](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1343) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Ice and Fire 1.8 adds lots of new content [\#1334](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1334) [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- QOL CT Feature Request: Coke dust to be able to be SAG Mill'd [\#1315](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1315) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Mod Feature Request: Oversaturation [\#1280](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1280) [[Status: Blocked](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Blocked)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- \[Quality of Life Feature Request\] AE2 Smart Dense Cable from 4x Smart Cable [\#1279](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1279) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Feature Request: Ultimate Stew/ Cosmic Meatballs Nutrition [\#1242](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1242) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Update Ice & Fire to version 1.8.1 [\#1340](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1340) [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)](<[Ricket](https://github.com/Ricket)>)

**Fixed bugs**

- Quest book completion glitch [\#1375](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1375) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Mekanism Induction Matrix shows wrong values. [\#1361](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1361) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Host can't invite lan players to better questing party [\#1360](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1360) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Recipe bug with making "disk platter" for open computers. [\#1358](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1358) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Airtight Seal is uncraftable [\#1353](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1353) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Freeze when throwing Dragon's Breath at ender dragon [\#1352](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1352) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Odd behaviour / Crashes with Modular Machinery Energy Inputs [\#1342](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1342) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Better Questing Party Quests Not Syncing [\#1336](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1336) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Infinite bronze exploit using industrialcraft 2 pipes [\#1332](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1332) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- \[DraconicEvolution\] Information Tablet can't download manifest [\#1314](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1314) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Building Gadgets Building Gadget is missing Building preview. [\#1313](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1313) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- EnderIO Conduit Filter Crash [\#1311](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1311) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Pattern Terminal Autofilling Sag Mill Recipes Crash [\#1296](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1296) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- \[1.65a\] Extreme server lag caused by Advanced Rocketry [\#1260](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1260) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Needs Testing](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Needs%20Testing)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Cyclic Piston Scepter duplicates Flux Points and Plugs [\#1243](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1243) [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- IC2 batch crafter creates several times more items than it should with overclocker upgrade [\#1209](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1209) [[Priority: High](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20High)] [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Xnet Energy Channel max transfer rate text shows object hashcode instead [\#1192](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1192) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

**Closed issues:**

- nbt mismatch with creative tank [\#1300](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1300) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)]
- EU2 Coils not able to be used as fuel \(Same as \#651\) [\#1284](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1284) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)]

## [1.68](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.68)

**Fixed bugs**

- Bibliocraft bookcase can not accept Integrated Dynamics book [\#1307](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1307) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- \[CoFH World\] Parse error [\#1306](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1306) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- \[MineTweaker\] Alumite alloying math incorrect [\#1305](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1305) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Rustic config bug [\#1278](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1278) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- RFTools Builder Exception Ticking World [\#1277](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1277) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Unable to craft Chemical Washer from Mekanism. [\#1221](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1221) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

**Closed issues:**

- Crash on Quest Claim [\#1319](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1319)
- E2E Crash on startup - foamfix deduplication error and possible solution [\#1318](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1318)
- Server I/O Permission Issues [\#1288](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1288) [[Priority: Critical](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Critical)]

**Merged pull requests:**

- Few questbook updates [\#1335](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1335) ([Discomanco](https://github.com/Discomanco))

## [1.67](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.67)

**Changes**

- Feature Request: Add Ender IO Ender tools harvest level [\#1297](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1297) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]

**Closed issues:**

- curseforge manual download broken [\#1290](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1290)
- Expert Java not responding [\#1285](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1285)
- Advanced Rocketry Space station cannot be used by multiple players [\#1252](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1252) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)]

## [1.66](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.66)

**Changes**

- \[Suggestion\] Allow the Immersive Engineering Metal Press to make Uranium Plate [\#1264](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1264) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]

**Fixed bugs**

- Shulker Crash [\#1273](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1273) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- \[1.65c\] /dank/null crash due to linkage issue with p455w0rdslib [\#1268](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1268) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- \[1.65c\] /dank/null crash after upgrading, downgrading and then upgrading [\#1262](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1262) [[Priority: Critical](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Critical)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Modpack freezes so when hovering over the bottom item slot of an Integrated Dynamics Machine Reader. [\#1259](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1259) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- \[1.65\] Exception ticking world caused by Advanced Rocketry [\#1258](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1258) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Update Common Capabilities to fix Int Dynamics / Tunnels Crash [\#1225](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1225) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Unable to attune Mantle of Stars [\#1198](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1198) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Dupe bug with /dank/null [\#1015](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1015) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.65a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.65a)

## [1.65](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.65)

**Changes**

- \[Suggestion\] Overloaded Armor Bar and Armor Toughness Bar [\#1227](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1227) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- EnderIO protectAgainstEnergyOverflow Set to Soft [\#1205](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1205) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Increase Modular Machinery Energy Buffer Size [\#1184](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1184) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Worley's Caves [\#1178](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1178) [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Feature requests [\#1091](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1091) [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Add boss related quests [\#883](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/883) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- More Exploration [\#692](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/692) [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- More Exploration [\#692](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/692) [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]

**Fixed bugs**

- DE Creative Exchanger Recipe Fixed [\#1220](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1220) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Error When Loading the Modpack: "Mod IDs can't be resolved" [\#1206](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1206) [[Status: Blocked](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Blocked)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Quark Stonelings EnderIO spawner crash [\#1197](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1197) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Chunk Load Thrashing [\#1194](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1194) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Storage scanner and tablet issue [\#1187](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1187) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Fluid duplication [\#1180](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1180) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- CC Adv Monitor & Chisels & Bits Chisel causes client crash [\#1179](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1179) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- XNet \(filtered\) mekanism gas channel server crash [\#1170](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1170) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- NuclearCraft Chemical Reactor crash creating Sulfur Dioxide [\#1168](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1168) [[Status: Blocked](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Blocked)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Quark Dropoff Button doesn't work on Iron Chests in 1.63 [\#1165](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1165) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Any XU2 recipe that requires xp doesn't show the crafting table recipe on JEI [\#1157](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1157) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Cyclic Wireless Transmitter next to Redstone Tunnel in Compact Machine causes NullPointerException [\#1139](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1139) [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- IC2 Machines not Dropping with Tools [\#1131](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1131) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Mekanism DMiner has hard time with Tin in the Deep Dark [\#1104](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1104) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Remove Thermal Foundation Compatibility for the RFTools Mob Spawner [\#1087](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1087) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Mekanism Digital Miner can be manipulated to get specific TC crystal [\#1028](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1028) [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Death from self-sacrifice dagger does not create grave, all items lost [\#800](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/800) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Confirmation Needed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Confirmation%20Needed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.64](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.64)

**Fixed bugs**

- Weird hovering issue after update [\#1166](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1166) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

**Merged pull requests:**

- Update tileEntityMode to new config format. [\#1169](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1169) ([cridenour](https://github.com/cridenour))

## [1.63a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.63a)

**Changes**

- Subtle Server Advertising [\#1161](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1161) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: High](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20High)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Crashing when using Building Gadgets [\#1138](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1138) [[Priority: High](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20High)] [[Status: Help Wanted](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Help%20Wanted)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Crafted AE2 Seeds are not accepted by Enrichment Chamber or Phytogenic Insolator [\#1114](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1114) [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- \[1.60\] Thaumcraft aspects not working in JEI [\#1092](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1092) [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

## [1.63](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.63)

**Changes**

- Akashic Tome Additions [\#1147](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1147) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Feature Request [\#1143](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1143) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Ice&Fire Siren Changes [\#1124](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1124) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Creative Powercell Quest Text [\#1146](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1146) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Compact Machines crash when changing its name. [\#1142](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1142) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Crash with Compact Machines [\#1141](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1141) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Black Hole Storage [\#1130](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1130) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Mekanism crash [\#1110](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1110) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- IC2 RTG exploit? [\#990](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/990) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

**Merged pull requests:**

- Typo Correction [\#1152](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1152) ([AntaeusNar](https://github.com/AntaeusNar))
- Fix Black Hole Controller Quest, closes \#1130 [\#1151](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1151) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Add Melter / Magma Crucible recipes for blood [\#1149](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1149) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Remove RTG Thermal Centrifuge recipe [\#1148](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1148) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Added Infinity Drill to Tool Overwrites Config [\#1123](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1123) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Loot Chest Rewards 3 to 1 [\#1113](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1113) ([Discomanco](https://github.com/Discomanco))

## [1.62](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.62)

**Fixed bugs**

- architecture Craft in a /dank/null/MK IV crash minecraft on select [\#1103](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1103) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Keybinding For Fullscreen - Disabled Fullscreen Borderless by default, can be changed by the player [\#1089](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1089) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Extended crafting Automation Interface doesn't detect table below [\#1085](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1085) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Automated User uncraftable [\#1084](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1084) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Industrial Foregoing BlackHole Controller Dupe Bug [\#1048](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1048) [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.61](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.61)

**Changes**

- Swap Mekanica with Mekanism [\#1093](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1093) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Infinity Drill has too low mining level [\#1079](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1079) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Feature request Mekanism Chemical Infuser [\#1073](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1073) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- RFTools spawner not spawning Modded creatures [\#1069](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1069) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Quark Cave Crystal UU-Matter Values [\#1067](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1067) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Status: Available](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Available)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Fullscreen Windowed \(Borderless\) for Minecraft [\#1066](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1066) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Crude Oil JEI Description [\#1062](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1062) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Additional Tips [\#74](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/74) [[Status: Help Wanted](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Help%20Wanted)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Relog makes space station go back to earth [\#1097](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1097) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Botania Ring of Magnetism Crash [\#1088](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1088) [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Applied Energestics 2 cable facades cannot be crafted with certain Chisel factory blocks [\#1078](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1078) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Botania Metals can't block cast from Tinkers [\#1077](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1077) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Creative gas tank recipe needs 512000/32000 tanks? [\#1075](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1075) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Horn of the Canopy using Slimy Leaves [\#1074](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1074) [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Can't get vanilla Mooshroom for peaceful rftools env controller upgrade [\#1072](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1072) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- GenDustry recipes are gone from JEI, and none of the machines are craftable. [\#1070](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1070) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Modular Machines don't actually require a Blueprint [\#1046](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1046) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- NuclearCraft Tinkers' Construct Integration [\#1044](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1044) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- JEI Resources - World Gen tab not showing [\#1024](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1024) [[Priority: Medium](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Medium)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- When trying to open the draconic evolution information tablet, it can't download the manifest [\#867](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/867) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Make Unique Ores Available from Orbital Laser Drill [\#693](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/693) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Smart Output breaks instantly with hand [\#648](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/648) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

**Merged pull requests:**

- Upped Infinity Drill Mining Level [\#1081](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1081) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))

## [1.60](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.60)

**Changes**

- Phosphor [\#1061](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1061) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Buff Environmental Tech Solar? [\#1034](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1034) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Enable Mystical Agriculture Brass Seeds? [\#1033](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1033) [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Add Loot Capacitor Tooltips [\#936](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/936) [[Marker: Mod](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Mod)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Thermal Expansion JEI plugin not working [\#1052](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1052) [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- typo in Chaotic Sharpening Kit quest description [\#1022](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1022) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Can not craft forestry farm parts [\#1021](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1021) [[Status: Cannot Reproduce](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Cannot%20Reproduce)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- NuclearCraft NBT issues \(TCon Patterns, Adv Inscribers, etc.\) [\#1016](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/1016) [[Priority: High](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20High)] [[Status: Fixed in Dev](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Fixed%20in%20Dev)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Creative Gas Tank Frame & Master Trophy Model Bugs [\#763](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/763) [[Priority: High](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20High)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Pams saplings cant be placed on biomes o plenty grass [\#558](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/558) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

**Merged pull requests:**

- Update Unbreakable Wand meta [\#1057](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1057) ([Discomanco](https://github.com/Discomanco))
- Creative Builders Wand 'uncraftable' [\#1056](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1056) ([Discomanco](https://github.com/Discomanco))

## [1.59a](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.59a)

**Changes**

- Add Decondensentrator recipe for NC Sulfuric Acid [\#952](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/952) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Priority: Low](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Priority:%20Low)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Unification Error Megathread [\#913](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/913) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]

**Fixed bugs**

- Mekanism ignores the client sounds off config setting [\#983](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/983) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Today's update 1.58 RFTools Advanced Powercells trouble [\#967](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/967) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Extra Cells 2 - Deuterium/Tritium disappearing when storage cells 100% full [\#756](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/756) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Flux JEI [\#726](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/726) [[Status: Completed](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Completed)] [[Status: Reported](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Status:%20Reported)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]

## [1.59](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/tree/1.59)

**Changes**

- Automatic production of Alumite [\#993](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/993) [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Add @Pam'sHarvestcraft support for @ImmersiveEngineering fermenter and squeezer [\#992](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/992) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Advanced Metallurgic Fabricator Recipes for Refined Obsidian/Glowstone [\#986](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/986) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Void Ore Miner Tier 6 JEI Description [\#985](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/985) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Void Ore Miner Tier 6 JEI Description [\#985](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/985) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)] [[Type: Suggestion](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Suggestion)]
- Botania Pure Daisy [\#975](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/975) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)]
- Update Unidict.cfg to cover Lapis and Emerald [\#979](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/979) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Enhancement](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Enhancement)](<[MaxNeedsSnacks](https://github.com/MaxNeedsSnacks)>)

**Fixed bugs**

- Remove Advanced Rocketry Gear Recipes [\#995](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/995) [[Marker: Script](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Script)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Removing Space station ID chip. [\#982](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/982) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Missing script updates in 1.58 [\#974](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/974) [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Using builders wand on Ultimate induction cells converts them to basic cells [\#970](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/970) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- OreDict Mob Heads [\#968](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/968) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- Mekanism Energized smelter quest not working [\#964](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/964) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]
- TiC and PlusTiC tools can't by repaired in Powered Diamond Anvil now [\#951](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/951) [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- TODO: Fix Mekanism Quest Line's NBT problems [\#939](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/939) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Mekanism Enrichment Chamber Quest Line [\#938](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/938) [[Marker: Quest](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Quest)] [[Type: Mod Issue](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Mod%20Issue)]
- Update Modular Machinery Config [\#934](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/issues/934) [[Marker: Config](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Marker:%20Config)] [[Type: Bug](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/labels/Type:%20Bug)]

**Merged pull requests:**

- Pull bot config updates from dev [\#1005](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/1005) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Found a bug, fixed a bug [\#998](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/998) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Remove Advanced Rocketry Gear Recipes [\#996](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/996) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Quest fixes [\#989](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/989) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- Blacklist Induction Cell stuff from BBW [\#980](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/980) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))
- /dank/null: Add itemSkull to OD blacklist [\#972](https://github.com/EnigmaticaModpacks/Enigmatica2Expert/pull/972) ([MaxNeedsSnacks](https://github.com/MaxNeedsSnacks))

\* _This Change Log was automatically generated by [github_changelog_generator](https://github.com/skywinder/Github-Changelog-Generator)_
