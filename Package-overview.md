This is an overview of all packages in the plugin code.

## Sources
Folder `src/main/kotlin`.

Package | Description
-- | --
[`maliwan.mcbl`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl) | General plugin-related code
[`maliwan.mcbl.command`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/commmand) | Command processors
[`maliwan.mcbl.entity`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/entity) | Entity behaviour
[`maliwan.mcbl.gui`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/gui) | HUD and user interfaces in inventories
[`maliwan.mcbl.inventory`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/inventory) | Ammunition backpack
[`maliwan.mcbl.loot`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/loot) | General loot pool definitions
[`maliwan.mcbl.loot.ammo`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/loot/ammo) | Ammo drops and pickups
[`maliwan.mcbl.loot.chests`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/loot/chests) | Loot chests
[`maliwan.mcbl.loot.drops`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/loot/drops) | Item loot drops
[`maliwan.mcbl.loot.gen`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/loot/gen) | Weapon generation
[`maliwan.mcbl.util`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/util) | General (Kotlin) utilities
[`maliwan.mcbl.util.music`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/util/music) | Music and melody abstraction
[`maliwan.mcbl.util.music.melody`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/util/music/melody) | All pre programmed melodies
[`maliwan.mcbl.util.plugin`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/util/plugin) | MCBorderlands-related utilities
[`maliwan.mcbl.util.spigot`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/util/spigot) | Spigot/Minecraft server related utilities
[`maliwan.mcbl.weapons`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons) | Definition and behaviour of weapons
[`maliwan.mcbl.weapons.gun`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun) | Behaviour and definition of specific guns
[`maliwan.mcbl.weapons.gun.behaviour`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour) | Gun behaviour and effects (see [Gun effect behaviours list](https://github.com/HannahSchellekens/MCBorderlands/wiki/Gun-effect-behaviours-list)).
[`maliwan.mcbl.weapons.gun.behaviour.launcher`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/launcher) | Custom Rocket Launcher behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.behaviour.pistol`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/pistol) | Custom Pistol behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.behaviour.rifle`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/rifle) | Custom Assault Rifle behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.behaviour.shotgun`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/shotgun) | Custom Shotgun behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.behaviour.smg`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/smg) | Custom SMG behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.behaviour.sniper`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/sniper) | Custom Sniper behaviour and unique gun definitions
[`maliwan.mcbl.weapons.gun.names`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/names) | Reads and provides weapon names
[`maliwan.mcbl.weapons.gun.parts`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/parts) | Weapon part and unique weapon part definitions
[`maliwan.mcbl.weapons.gun.pattern`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/pattern) | Bullet pattern data structures
[`maliwan.mcbl.weapons.gun.stats`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/stats) | Reads and provides weapon base stats.

## Resources
Folder `src/main/resources`.

Package | Description
-- | --
[`/`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/resources) | Spigot-plugin information
[`gun`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/resources/gun) | Gun information
[`gun.base`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/resources/gun/base) | Base stats for guns
[`gun.names`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/resources/gun/names) | Default gun names