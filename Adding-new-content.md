The following page describes how to add new content to the plugin.
If you want to contribute, make sure to [fork the project](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) and send in a [pull request](https://github.com/HannahSchellekens/MCBorderlands/pulls).
One of the project authers will review your contribution.
If no changes are required your contribution will be added to the plugin!
Make sure to read the [contribution guidelines](https://github.com/HannahSchellekens/MCBorderlands/blob/master/CONTRIBUTING.md) and the information down below.

Jump to adding a new:
- [Gun engine property](#adding-a-new-gun-engine-property)
- [Named enemy](#adding-a-new-named-enemy)
- [Unique weapon](#adding-a-new-unique-weapon)

## Adding a new gun engine property
TBA

## Adding a new named enemy
TBA

## Adding a new unique weapon

### 1. Create behaviour class
Create a new class for your new weapon in the [`maliwan.mcbl.weapons.gun.behaviour.*`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour) package implementing the `UniqueGun` and `PostGenerationBehaviour` interfaces.
Make sure to pick the correct sub package matching the weapon class of your unique gun. The class must be the name of gun in PascalCase.

Copy the following skeleton code to your new class:

```kotlin
package maliwan.mcbl.weapons.gun.behaviour.launcher

import maliwan.mcbl.weapons.gun.*
import maliwan.mcbl.weapons.gun.behaviour.PostGenerationBehaviour
import maliwan.mcbl.weapons.gun.behaviour.UniqueGun
import maliwan.mcbl.weapons.gun.parts.PistolParts

/**
 * @author <author name>
 */
open class NewUniqueWeapon : UniqueGun, PostGenerationBehaviour {

    override val baseName = "New Unique Weapon"
    override val redText = "Red text"

    override fun onFinishGeneration(properties: GunProperties, assembly: WeaponAssembly) {
        /* Replace by the manufacturer part the unique weapon part replaces. */
        PistolParts.Barrel.MALIWAN.applyStatModifiers(properties)
        statModifiers.applyAll(properties)
    }

    companion object {

        val statModifiers = statModifierList {
        }
    }
}
```

### 2. Pick weapon part
Determine for yourself which weapon part in the final gun assembly provides the unique gun effect.
The gun engine (after following the later steps) will replace one of the gun's parts by this unique weapon part.
This also means that the default manufacturer effects will not be applied.
Use the first line in `onFinishGeneration(GunProperties, WeaponAssembly)` to apply the manufacturer weapon part bonuses (see skeleton code in step 1).

General guidelines for picking the weapon part:
- **barrel**: for almost all major effects, bullet patterns and gimmicks, when in doubt: pick the barrel
- **grip**: for effects related to reloading, trigger effects and magazine manipulation
- **capacitor**: for elemental effects
- **accessory**: in very niche cases when meant to add functionality instead of changing existing functionality, rarely used
- **stock**: recoil and accuracy effects, generally not used
- **exhaust**: fly patterns, only rocket launchers

### 3. Register weapon part
Add the weapon part to the corresponding part enum in the [`maliwan.mcbl.weapons.gun.parts`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/parts) package.
Make sure to match your gun part with the correct weapon class and weapon part type.
E.g. a new pistol barrel must be put in the [`maliwan.mcbl.weapons.gun.parts.PistolParts.Barrel`](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/parts/PistolParts.kt) enum class.

The unique parts are defined at the end of the enums after the following markers:
```kotlin

// Unique <weapon part>.

```
Add your entry like this:
```kotlin
NEW_UNIQUE_WEAPON(Manufacturer.MALIWAN, "New Unique Weapon", behaviours = listOf(NewUniqueWeapon())),
```
The enum name is the SCREAMING_SNAKE_CASE variant of the weapon name.
You can add your behaviour class you made in step 1 to the list of behaviours.
You can stack effects by adding multiple gun behaviours in that list.

### 4. Register rarity and unique weapon
The plugin will pick a random unique gun from the master list of unique guns in [`maliwan.mcbl.weapons.gun.parts.UniqueGunParts`](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/parts/UniqueGunParts.kt). This file contains a list of unique gun parts for each supported rarity type: `pearlescentParts`, `legendaryParts`, `epicParts` and `rareParts`. Add an entry to the correct list for your new gun. Make sure to put it at a somwhat logical place among the others.

For our example (in `rareParts`):
```kotlin
UniqueGunPart.UniqueWeaponPart(Manufacturer.MALIWAN, WeaponClass.PISTOL, PistolParts.Barrel.NEW_UNIQUE_WEAPON),
```
Make sure to match the manufacturer with step 1, and to match the weapon class and part with step 2 and 3.

If the effects are applied by the capacitor, use `UniqueGunPart.UniqueCapacitor` instead of `UniqueGunPart.UniqueWeaponPart`.

### 5. Implement your effect
Below are some pointers for implementing your gun effect.
Look around in the [`maliwan.mcbl.weapons.gun.behaviour`](https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/kotlin/maliwan/mcbl/weapons/gun/behaviour) package to see how other effects are implemented.
This gives you a good intuition for how to implement different effects.

#### Update gun properties
Use `onFinishGeneration` to finish up the modifications to the [`GunProperties`](https://github.com/HannahSchellekens/MCBorderlands/blob/master/src/main/kotlin/maliwan/mcbl/weapons/gun/GunProperties.kt). Do not remove the `statModifiers.applyAll(properties)` line, even if there are no stat modifiers. Refrain from applying standard stat modifiers in the `onFinishGeneration` method. Use the [companion object](#add-stat-modifiers) instead.

#### Add stat modifiers
You can add the stat modifiers in the `companion object`.
The `statModifierList` function provides a builder for creating a stat modifier list.
Please use multiplications instead of divisions.

![image](https://github.com/user-attachments/assets/50bd22e8-1866-4339-84e0-f6d26a033d6e)

#### Add behaviour
You can hook into the gun engine by implementing gun behaviours.
Two of those are already present in the skeleton code from step 1: `UniqueGun` and `PostGenerationBehaviour`.
All available hooks can be found on the [gun effect behaviour list page](https://github.com/HannahSchellekens/MCBorderlands/wiki/Gun-effect-behaviours-list).

#### Fixed gun parts and/or elements
When you want the gun to use fixed gun parts, you have to change the original gun assembly.
Do this by implementing the `UpdateAssemblyBehaviour` interface.
You can change the assembly by returning a new weapon assembly by overriding `updateAssembly(WeaponAssembly)`.

See the example below for a fixed Cryo-element:
```kotlin
override fun updateAssembly(assembly: WeaponAssembly): WeaponAssembly {
    // Always cryo.
    return assembly.replaceCapacitor(Capacitor.CRYO)
}
```
