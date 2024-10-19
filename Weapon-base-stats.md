All manufacturers use certain base values for several weapon stats.
You can find the exact values in the tables down below.
these tables are based on the Borderlands 2 values for manufacturers, but normalised to a Minecraft context (approximately 0.0003 scaling factor).
Some values are tweaked based on personal preference and insight into balance.

**Note:** The values in the tables below are from a separate source than the stat files in the code. There might be value discrepancies between the two. The stat files in the code are leading. See: https://github.com/HannahSchellekens/MCBorderlands/tree/master/src/main/resources/gun/base

## Grade scaling
Each weapon grade (common, uncommon, rare and epic+) provides a boost to the base stats of the weapon.
This modifier is determined on generation and uses a normal distribution (mean: COMMON/UNCOMMON/RARE/EPIC in table, standard deviation: σ0/σ1/σ2/σ3 in table) to generate a random modifier.
In practice, these values will allow top 1% common guns to be better than bottom 1% rare guns (and similarly for the other grades).
Legendary and Pearlescent weapons will use the epic grade modifiers.
It is their unique effects that will often make them stronger than their epic counterparts.

## Stat tables
### Pistols
Stat | Bandit | Dahl | Hyperion | Jakobs | Maliwan | Tediore | Torgue | Vladof | Atlas |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage | 1,54 | 1,51 | 1,62 | 2,38 | 1,95 | 1,56 | 2,16 | 1,57 | 2,02 | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size | 38 | 16 | 15 | 6 | 6 | 13 | 7 | 20 | 12 | * | 1,0 | 1,2 | 1,32 | 1,44 |   | 0,045 | 0,04 | 0,035 | 0,025
Reload Time (Ticks) | 60 | 37 | 39 | 42 | 40 | 26 | 44 | 44 | 36 | + | 0 | -1 | -3 | -5 |   |   |   |   |  
Fire Rate | 3,8 | 3,2 | 5,0 | 2,2 | 2,5 | 4,8 | 2,0 | 8,0 | 3,9 | * | 1,00 | 1,03 | 1,06 | 1,09 |   |   |   |   |  
Burst Count | 1 | 3 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |  
Elemental Chance | 0,12 | 0,12 | 0,12 | 0,12 | 0,156 | 0,12 | 0,12 | 0,12 | 0,12 | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s | 1,62 | 1,35 | 1,35 | 1,08 | 2,03 | 1,62 | 1,62 | 1,35 | 1,08 | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy | 0,817 | 0,91 | 0,965 | 0,945 | 0,931 | 0,873 | 0,842 | 0,861 | 0,92 | + | 0,000 | 0,002 | 0,004 | 0,007 |   |   |   |   |  
Recoil | 0,992 | 0,995 | 0,996 | 0,993 | 0,994 | 0,994 | 0,992 | 0,993 | 0,995 | + | 0,0000 | 0,0005 | 0,0008 | 0,0011 |   |   |   |   |  
Gravity | 0,016 | 0,016 | 0,016 | 0,016 | 0,016 | 0,016 | 0,008 | 0,016 | 0 |   |   |   |   |   |   |   |   |   |  
Bullet Speed | 90,0 | 90,0 | 105,0 | 97,5 | 90,0 | 90,0 | 90,0 | 90,0 | 70,0 |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier | 0 | 0 | 0 | 0,5 | 0 | 0 | 0 | 0 | 0 |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) | 0,3 | 0,3 | 0,3 | 0,3 | 0,5 | 0,3 | 0,8 | 0,3 | 0,3 |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |  

### Shotguns
Stat | Bandit |   | Hyperion | Jakobs |   | Tediore | Torgue |   |   |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage | 0,76 |   | 0,57 | 0,83 |   | 0,69 | 0,83 |   |   | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size | 12 |   | 7 | 2 |   | 5 | 4 |   |   | * | 1,0 | 1,2 | 1,32 | 1,44 |   | 0,045 | 0,04 | 0,035 | 0,025
Reload Time (Ticks) | 82 |   | 70 | 56 |   | 50 | 76 |   |   | + | 0 | -1 | -3 | -5 |   |   |   |   |  
Fire Rate | 1,3 |   | 2,5 | 4,5 |   | 1,5 | 1,0 |   |   | * | 1,00 | 1,03 | 1,06 | 1,09 |   |   |   |   |  
Burst Count | 1 |   | 1 | 1 |   | 1 | 1 |   |   |   |   |   |   |   |   |   |   |   |  
Elemental Chance | 0,08 |   | 0,08 | 0,08 |   | 0,08 | 0,08 |   |   | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s | 1,35 |   | 1,08 | 0,81 |   | 1,35 | 1,35 |   |   | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy | 0,32 |   | 0,46 | 0,57 |   | 0,51 | 0,54 |   |   | + | 0,000 | 0,002 | 0,004 | 0,007 |   |   |   |   |  
Recoil | 0,7 |   | 0,83 | 0,72 |   | 0,76 | 0,7 |   |   | + | 0,0000 | 0,0005 | 0,0008 | 0,0011 |   |   |   |   |  
Gravity | 0,016 |   | 0,016 | 0,016 |   | 0,016 | 0,008 |   |   |   |   |   |   |   |   |   |   |   |  
Bullet Speed | 90,0 |   | 105,0 | 97,5 |   | 90,0 | 90,0 |   |   |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier | 0 |   | 0 | 0,5 |   | 0 | 0 |   |   |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) | 0,3 |   | 0,3 | 0,3 |   | 0,3 | 0,8 |   |   |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot | 1 |   | 1 | 1 |   | 1 | 1 |   |   |   |   |   |   |   |   |   |   |   |  

### Snipers

Stat |   | Dahl | Hyperion | Jakobs | Maliwan |   |   | Vladof |   |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage |   | 3,46 | 4,00 | 4,33 | 3,57 |   |   | 3,25 |   | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size |   | 6 | 5 | 6 | 5 |   |   | 8 |   | * | 1,0 | 1,2 | 1,32 | 1,44 |   | 0,045 | 0,04 | 0,035 | 0,025
Reload Time (Ticks) |   | 80 | 80 | 100 | 80 |   |   | 80 |   | + | 0 | -1 | -3 | -5 |   |   |   |   |  
Fire Rate |   | 1,5 | 1,0 | 1,2 | 1,4 |   |   | 4,0 |   | * | 1,00 | 1,02 | 1,05 | 1,07 |   |   |   |   |  
Burst Count |   | 3 | 1 | 1 | 1 |   |   | 1 |   |   |   |   |   |   |   |   |   |   |  
Elemental Chance |   | 0,3 | 0,3 | 0,3 | 0,4 |   |   | 0,3 |   | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s |   | 1,35 | 1,35 | 1,08 | 2,03 |   |   | 1,35 |   | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy |   | 0,98 | 0,985 | 0,98 | 0,985 |   |   | 0,97 |   | + | 0,000 | 0,001 | 0,0025 | 0,004 |   |   |   |   |  
Recoil |   | 0,993 | 0,995 | 0,98 | 0,9945 |   |   | 0,993 |   | + | 0,0000 | 0,001 | 0,0017 | 0,0022 |   |   |   |   |  
Gravity |   | 0,016 | 0,016 | 0,016 | 0,013 |   |   | 0,016 |   |   |   |   |   |   |   |   |   |   |  
Bullet Speed |   | 90,0 | 105,0 | 97,5 | 80,0 |   |   | 90,0 |   |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier |   | 3 | 3 | 4,2 | 3 |   |   | 3 |   |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) |   | 0,3 | 0,3 | 0,3 | 0,5 |   |   | 0,3 |   |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot |   | 1 | 1 | 1 | 1 |   |   | 1 |   |   |   |   |   |   |   |   |   |   |  
Recoil angle |   | -4 | -4 | -5 | -3 |   |   | -3 |   |   |   |   |   |   |   |   |   |   |  


### SMGs
Stat | Bandit | Dahl | Hyperion |   | Maliwan | Tediore |   |   |   |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage | 1,01 | 0,97 | 0,98 |   | 0,92 | 0,93 |   |   |   | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size | 58 | 27 | 24 |   | 20 | 24 |   |   |   | * | 1,0 | 1,2 | 1,32 | 1,44 |   | 0,045 | 0,04 | 0,035 | 0,025
Reload Time (Ticks) | 84 | 60 | 54 |   | 64 | 38 |   |   |   | + | 0 | -1 | -3 | -5 |   |   |   |   |  
Fire Rate | 8,7 | 6,5 | 9,7 |   | 9,0 | 9,3 |   |   |   | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
Burst Count | 1 | 4 | 1 |   | 1 | 1 |   |   |   |   |   |   |   |   |   |   |   |   |  
Elemental Chance | 0,1 | 0,1 | 0,1 |   | 0,14 | 0,1 |   |   |   | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s | 1,62 | 1,35 | 1,35 |   | 2,03 | 1,62 |   |   |   | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy | 0,81 | 0,903 | 0,957 |   | 0,923 | 0,865 |   |   |   | + | 0,000 | 0,002 | 0,004 | 0,007 |   |   |   |   |  
Recoil | 0,993 | 0,996 | 0,9965 |   | 0,995 | 0,995 |   |   |   | + | 0,0000 | 0,0005 | 0,0008 | 0,0011 |   |   |   |   |  
Gravity | 0,016 | 0,016 | 0,016 |   | 0,016 | 0,016 |   |   |   |   |   |   |   |   |   |   |   |   |  
Bullet Speed | 90,0 | 90,0 | 105,0 |   | 90,0 | 90,0 |   |   |   |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier | 0 | 0 | 0,1 |   | 0 | 0 |   |   |   |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) | 0,15 | 0,15 | 0,15 |   | 0,3 | 0,15 |   |   |   |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot | 1 | 1 | 1 |   | 1 | 1 |   |   |   |   |   |   |   |   |   |   |   |   |  


### Assault Rifles
Stats | Bandit | Dahl |   | Jakobs |   |   | Torgue | Vladof | Atlas |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage | 1,03 | 1,08 |   | 1,95 |   |   | 1,78 | 1,17 | 1,55 | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size | 46 | 18 |   | 10 |   |   | 12 | 20 | 16 | * | 1,0 | 1,2 | 1,32 | 1,44 |   | 0,045 | 0,04 | 0,035 | 0,025
Reload Time (Ticks) | 100 | 72 |   | 76 |   |   | 74 | 70 | 70 | + | 0 | -1 | -3 | -5 |   |   |   |   |  
Fire Rate | 6,7 | 5,9 |   | 4,8 |   |   | 4,0 | 8,7 | 6,9 | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
Burst Count | 1 | 4 |   | 1 |   |   | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |  
Elemental Chance | 0,09 | 0,09 |   | 0,07 |   |   | 0,09 | 0,09 | 0,09 | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s | 1,62 | 1,35 |   | 1,08 |   |   | 1,62 | 1,35 | 1,08 | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy | 0,8 | 0,89 |   | 0,941 |   |   | 0,893 | 0,902 | 0,912 | + | 0,000 | 0,002 | 0,004 | 0,007 |   |   |   |   |  
Recoil | 0,992 | 0,994 |   | 0,992 |   |   | 0,991 | 0,993 | 0,993 | + | 0,0000 | 0,0005 | 0,0008 | 0,0011 |   |   |   |   |  
Gravity | 0,016 | 0,016 |   | 0,016 |   |   | 0,016 | 0,016 | 0 |   |   |   |   |   |   |   |   |   |  
Bullet Speed | 90,0 | 90,0 |   | 90,0 |   |   | 90,0 | 90,0 | 70,0 |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier | 0 | 0 |   | 0 |   |   | 0 | 0 | 0 |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) | 0,3 | 0,3 |   | 0,3 |   |   | 0,5 | 0,3 | 0,3 |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot | 1 | 1 |   | 1 |   |   | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |  
homingStrength | 0 | 0 |   | 0 |   |   | 0 | 0 | 0,01 |   |   |   |   |   |   |   |   |   |  

### Rocket Launchers
Stat | Bandit |   |   |   | Maliwan | Tediore | Torgue | Vladof |   |   | COMMON | UNCOMMON | RARE | EPIC |   | σ0 | σ1 | σ2 | σ3
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Base Damage | 12,97 |   |   |   | 28,06 | 27,04 | 37,86 | 18,39 |   | * | 1,0 | 1,2 | 1,4 | 1,6 |   | 0,058 | 0,052 | 0,045 | 0,022
Magazine Size | 5 |   |   |   | 2 | 2 | 2 | 4 |   | * | 1,0 | 1,4 | 1,7 | 1,9 |   | 0 | 0,1 | 0,1 | 0,2
Reload Time (Ticks) | 160 |   |   |   | 104 | 60 | 140 | 96 |   | + | 0 | -4 | -8 | -13 |   |   |   |   |  
Fire Rate | 1,0 |   |   |   | 1,0 | 1,0 | 1,0 | 2,2 |   | * | 1,00 | 1,1 | 1,2 | 1,3 |   |   |   |   |  
Burst Count | 1 |   |   |   | 1 | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |   |  
Elemental Chance | 0,28 |   |   |   | 0,6 | 0,24 | 0,24 | 0,24 |   | * | 1,00 | 1,04 | 1,08 | 1,12 |   |   |   |   |  
MC Elemental Dmg/s | 1,62 |   |   |   | 2,03 | 1,62 | 1,62 | 1,35 |   | * | 1,00 | 1,2 | 1,4 | 1,6 |   | 0,05 | 0,05 | 0,04 | 0,03
Accuracy | 0,788 |   |   |   | 0,899 | 0,749 | 0,717 | 0,788 |   | + | 0,000 | 0,008 | 0,016 | 0,025 |   |   |   |   |  
Recoil | 0,8 |   |   |   | 0,84 | 0,82 | 0,8 | 0,83 |   | + | 0,0000 | 0,001 | 0,002 | 0,0035 |   |   |   |   |  
Gravity | 0,005 |   |   |   | 0,005 | 0,005 | 0,005 | 0,005 |   |   |   |   |   |   |   |   |   |   |  
Bullet Speed | 60,0 |   |   |   | 60,0 | 60,0 | 40,0 | 60,0 |   |   |   |   |   |   |   |   |   |   |  
Bonus Crit Multiplier | 0 |   |   |   | 0 | 0 | 0 | 0 |   |   |   |   |   |   |   |   |   |   |  
Splash Radius (if elt) | 2 |   |   |   | 3 | 2 | 4 | 2 |   |   |   |   |   |   |   |   |   |   |  
Ammo Per Shot | 1 |   |   |   | 1 | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |   |  
Projectile Count | 3 |   |   |   | 1 | 1 | 1 | 1 |   |   |   |   |   |   |   |   |   |   |  
Recoil angle | -5,5 |   |   |   | -4 | -4 | -6 | -3 |   |   |   |   |   |   |   |   |   |   |  
Free Shot Chance | 0 |   |   |   | 0 | 0 | 0 | 0,33 |   |   |   |   |   |   |   |   |   |   |  