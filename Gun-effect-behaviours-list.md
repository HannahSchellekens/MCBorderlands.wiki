Custom gun effects are implemented using [GunBehaviour](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/GunBehaviour.kt)-hooks.
These are interfaces that are checked for in the gun engine and allow you to add custom behaviour at certain execution points. All available behaviours can be found in the [source code](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/GunBehaviour.kt) or in the list below.

All implemented gun behaviours can be found in the [`mcbl.maliwan.weapons.gun.behaviour`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour) package.
See these implementations for example gun effects.

Behaviour | Description
-- | --
BulletEffectBehaviour | Adds effects to firing the bullet. Often used in combination with [`WeaponEventHandler.scheduleEffect`](https://github.com/HannahSchellekens/MCBorderlands/blob/e63b4c28051ae702587214cfefaf7d33bfd9e115/src/main/kotlin/maliwan/mcbl/weapons/WeaponEventHandler.kt#L696) to schedule a delayed bullet effect.
BulletPatternProvider | Use a custom bullet pattern for the gun. See the [`maliwan.mcbl.weapons.gun.pattern`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/pattern) package for available bullet patterns.
BulletSoundProvider | Determine which sound to play when the gun fires.
BulletTypeProvider | Determine which type of [Projectile](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/entity/Projectile.html) entity the gun shoots. Must be a projectile entity.
CustomBaseNameProvider | Overrides the default gun name by this name. Multiple gun parts with a custom name (should..) join all custom names together.
CustomGunExecutionBehaviour | When a gun adds a specific kind of [GunExecution](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/GunExecution.kt) implementation.
CyanTextProvider | Provides cyan flavour text for the weapon card.
DefaultPrefixProvider | Gun has a default prefix for gun names that should be used when no accessory is present.
FibWeaponCard | Makes the visuals on the weapon card show false information.
GunExecutionInitializationBehaviour | Post processor for after the [GunExecution](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/GunExecution.kt) has been initialized.
OverrideManufacturerOnWeaponCard | Provides a differnt name for the manufacturer shown on the weapon card. This is purely visual. The actual manufacturer does not change.
PostBulletBounceBehaviour | Add functionality for after a bullet bounces.
PostBulletLandBehaviour | Adds behaviour to bullets landing, after the regular processing.
PostGenerationBehaviour | Adds behaviour for after the gun has been generated. This behaviour is used by almost all gun behaviour to modify the base stats of the gun.
PostGunShotBehaviour | Adds behaviour for just after a gun is shot.
PostKillBehaviour | Adds behaviour after a weapon kills an entity. The damage type can sometimes trigger multiple times with the melee damage being extra. This is a bug.
PreBulletLandBehaviour | Adds a preprocessor for bullets after they have just landed, but before damage calculations and effects.
PreGunShotBehaviour | Adds behaviour for just before a gun is shot.
RedTextProvider | Provides red flavour text for the weapon card.
ReloadBehaviour | Adds behaviour before and/or after a gun gets reloaded.
TalkWhenFiring | Makes the gun talk (send chat messagse) when firing.
TalkWhenReloading | Makes the gun talk (send chag messages) when reloading.
UniqueGun | A unique gun has a custom name and rex text: a combination of CustomBaseNameProvider and RedTextProvider.
UpdateAssemblyBehaviour | Post processor for assemblies allowing classes to modify the final weapon assembly. This is often used to replace the capacitor to have a fixed element.
UpdateReloadGrenadeBehaviour | Provides a modified [CustomGrenadeManager.CustomGrenade](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/CustomGrenadeManager.kt) that is being thrown on a Tediore-reload (see [GrenadeOnReload](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour/GrenadeOnReload.kt)).