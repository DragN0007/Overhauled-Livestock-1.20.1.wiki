## Commonside

_Commonside configurations apply to the server/ world. They consist of things like mechanics, timers, and other general mod settings._

"Welcome to Livestock Overhaul! You can turn off any O-Animal from spawning in this config, among other things.
Please note that LO *DOES NOT CHANGE SPAWN RATES* because O-Animals simply replace existing vanilla ones.
If you have an issue with too many O-Animals spawning, check your other mods. LO does not have it's own spawn rates, you'll have to change vanilla animal spawn rates to see differences in spawning."

# Spawning

### Replace Spawn Egg Vanilla Animals

Should vanilla animals spawned via Spawn Egg be replaced with O-Animals?

Note that if this is turned on, all previously-spawned vanilla animals will be converted regardless of spawn type.

Default: false

### Spawn Rate Prevention Percent

Percent of O-Animals that should be removed on-spawn. Higher the number = more O-Animals removed.

This may help lower-end servers or computers run LO a little better if set to a higher value, since not as many animals will spawn. Only affects common farm animals (since they spawn most often) and does not affect anything vanilla or from other mods.

Default: 0.30

### Replacers

All O-Animals can be turned off individually with their "Replacer" configs. Turning them to false means you no longer want that O-Animal to replace vanilla animals naturally anymore.

Default (all): true

# Husbandry

### Genders Affect Byproducts

Should an animal's gender affect the ability to get byproducts from it?

Default: true

### Genders Affect Breeding
Should an animal's gender affect how it breeds?

Default: true

### Chicken Egg Lay Cooldown

Minimum amount of time, in ticks, that an O-Chicken can lay an unfertilized egg.

Default: 12000 (10 Min)

### Average Milking Cooldown

Amount of time, in ticks, that you must wait to milk a non-dairy-breed animal.

Default: 48000 (40 Min)

### Dairy Breed Milking Cooldown

Amount of time, in ticks, that you must wait to milk a dairy-breed animal.

Default: 12000 (10 Min)

### Wool Regrowth Time
Amount of time, in ticks, that you must wait to shear an O-Sheep, Goat or Llama.

Default: 24000 (20 Min)

### Chicken Egg Lay Amount
Amount of Fertilized Eggs a hen should lay after mating.

Default: 3

# Herding

### Animals Herd Together
Should animals, like cows, herd together?

Default: true

### Cow Herd Maximum
Maximum amount of O-Cows that can herd together.

Default: 8

### Horse Herd Maximum
Maximum amount of O-Horses that can herd together.

Default: 3

### Sheep Herd Maximum
Maximum amount of O-Sheep that can herd together.

Default: 8

### Llama Herd Maximum
Maximum amount of O-Llamas that can herd together.

Default: 3

# QoL

### Use Vanilla Animal Loot
Should O-Animals use vanilla loot instead of the loot included in the mod?

Default: false

### Naturally Spawning O-Horse Breeds
Should O-Horses be able to spawn with any breed naturally? (They spawn only as wild Mustangs by default)

Default: false

### Base Horse Sprint Time
Base time an O-Horse can run for at full speed, in seconds.

Default: 45

### Horse Hair Growth Progression
Should O-Horses's manes and tails be able to grow over time?

Default: true

### Horse Hair Growth Time
Amount of time, in ticks, it takes for a horse's mane or tail to grow to the next stage.

Default: 72000 (60 Min)

### Spawn By Breed & Biome
Should O-Animals' colors, markings, and other genetic attributes depend on their breed and gender, along with their breed depending on the biome?

Default: true

### Eye Colors By Coat Color/ Markings
Should O-Animals' eye colors, if applicable, depend on their coat/ coloring?

Default: true

### Advanced Horse Turning
Should O-Horses and other mounts turn their heads similarly to old 1.12 horses when ridden?

Turning this off will make mounts use the post-1.12 turning, which is simply just pivoting in place.

Default: true

### Cow Bell Ding
Should cow bells make noise/ ding?

Default: true

### Horses Scare Herd Animals
Should O-Cows, O-Sheep, and wild O-Horses herd/ run away from mounted horses?

Default: true

### Ground Tie When Dismounted
Should O-Mounts "ground tie", or stop moving around, when saddled & dismounted?

Default: true

### Debug Logs On [DEV]
Should debug logs run? This will spam the console with logs, so it's best turned off unless you're a dev or testing on your server temporarily.

Default: false

# Miscellaneous

### Allow Unicorn Breeding
Should Unicorns be able to breed?

Default: false

### Occasional Horse Turns Undead
Should O-Horses have a small chance to turn Undead upon death?

Default: true

### Undead Decomp Stage Time
Amount of time, in ticks, it takes for an Undead Horse to decompose to the next stage.

Default: 72000 (60 Min)

### Allow Special Event Blanket Crafting
Should players be able to craft special event blankets? If this is false, servers can give out blankets as free event rewards instead (cannot be a real currency payment).

Default: true

# Uninstalling 

### Failsafe O-Animal -> Vanilla Animal Converter
Should all O-Animals be converted back into a vanilla counterpart? Make sure all replacers are turned to false before running.

WARNING: This should be used *sparingly*, and only when needed/ if this mod is about to be removed.

Default: false