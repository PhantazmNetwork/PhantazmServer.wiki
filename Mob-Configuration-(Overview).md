# Overview
## Structure
Generally, for consistency purposes and ease of navigation, a mob config file should follow this root-level structure in this order:

- `key`
- `type`
- `pathfinding`
- `showNameTag`
- `meta`
- `extra`
- `equipment`
- `attributes`
- `skills`
- `goals`
- [custom Element skill, selector or validator paths]

With the exception of `key`, `type` and `pathfinding`, any of the above can be omitted from the file if unused. In that case, it's preferred to delete a property entirely instead of appending `{}` for blocks or `[]` for lists.

The following is a basic example that uses this convention:
```yml
key: some_zombie
type: minecraft:zombie
pathfinding:
  type: proxima.path_settings.ground
  jumpHeight: 1.25
  fallTolerance: 4
  stepHeight: 0.5

showNameTag: false

meta:
  customName: <green>Some Zombie</green>

extra: {}

equipment:
  LEGGINGS: '{id:"leather_leggings"}'

attributes:
  generic.max_health: 10

skills:
  - type: mob.skill.play_sound
    trigger: SPAWN
    selector:
      type: /thisCanBeNamedAnything
    sound: { name: 'minecraft:entity.lightning_bolt.thunder', source: PLAYER, volume: 100.0, pitch: 1.0 }

goals:
  - type: mob.goal_applier.collection
    goalCreators:
      - type: zombies.mob.goal.break_window
        breakTicks: 1
        breakCount: 1
        breakRadius: 0.5

thisCanBeNamedAnything:
  type: mob.selector.self
```

In practice, `showNameTag`, which already defaults to false, and `extra`, which has no child properties, would be deleted in this example. Here, they're just used to illustrate the layout.

When configuring for Phantazm, all conventions must be followed to ensure congruency.

## Mob Key

Without the mob `key` property, there is no mob file. It determines the mob's internal ID and, for obvious reasons, it has no default and it must be unique for every mob file — otherwise, you have a conflict which may result in an exception when the server tries to spawn the mob.

In the rest of the configuration schema, the `key` is used in any circumstance where this particular mob needs to be referred to. Currently, that only includes various forms of the shooting ability (guns and the mob skill), mob spawning, as well as round configurations for both Endless and regular modes.

### Convention

The key naming convention we use is all lowercase, separating individual words with underscores. Mobs for the default difficulty of a map do not need to have a suffix, otherwise you should append `_[difficulty]`, e.g. `some_zombie_cursed`, to the end of the key. Mobs specific to an Endless instance of a map have `_endless-[map acronym]`, e.g. `some_zombie_endless-fg`, unless the map is Endless-only — in which case, this is not necessary to indicate.

Currently, in both the mob spawning skill and the Endless config, you must include it with the `phantazm:` prefix, e.g. `phantazm:some_zombie`. In the shooting abilities and the regular round config, you _can_ use it with the prefix but you do not have to.

## Mob Type

The `type` property is frequently used across an average mob file, but its purpose depends on the property it's nested under. The root-level `type` determines the entity type that spawns, and it must point to a [single, valid Minecraft resource location for an entity](https://minecraft.wiki/w/Java_Edition_data_values#Entities). This includes the `minecraft:` prefix at the beginning.

For example, to make your mob a zombie, you would use `type: minecraft:zombie`.

Without this property, the file isn't valid. It has no default and each mob must be associated with an entity type.

## Pathfinding

The pathfinding property and its children have no default and, as such, its block must be included in full in each file. The only exception is `targetDeviation`.

It takes the form:
```yml
pathfinding:
  type: proxima.path_settings.ground
  jumpHeight: 1.25
  fallTolerance: 4
  stepHeight: 0.5
  targetDeviation: 0
```

- `type`: This determines what kind of pathfinding the mob will use. Currently, the only possible value is `proxima.path_settings.ground`, which controls gravity-bound mobs.

- `jumpHeight`: This controls how far a mob can jump. For most mobs, you should use 1.25 at minimum, which is close to the vanilla jump height for zombies. Otherwise, they may not jump up on some partial blocks that they would be able to on vanilla.

- `fallTolerance`: This controls the distance a mob is **willing** to fall through, e.g. with a value of 5, a mob will consider up to 5-block falls in its pathfinding if there are any. This is irrelevant to fall damage. To avoid issues, the minimum we are using is 4.

- `stepHeight`: This controls how far a mob will **warp up** (not jump) to a block. You should use 0.5 at minimum, which would enable the mob to step on stairs and slabs without having to jump on each.

- `targetDeviation`: This is the maximum distance at which a mob will stop from a player, but not the minimum — it will not attempt to move out of the way if it's closer than that to its target. It defaults to 0, and as such is only present in configs for purely ranged mobs. Do not include it if you expect your ranged mob to deal melee attacks in any significant capacity.

With the exception of `type`, which takes in an Element resource, these properties take a double value measured in blocks.

The listed minimums are not a hard rule, as there are circumstances where you may not want to follow it, e.g. to keep a mob on top of a flat, raised platform, you would set `fallTolerance` to 0.

### Convention

The only notable convention for `pathfinding` is that its child properties should be written in the above order. As long as there's only one, it does not matter whether you use a trailing zero on a whole number or not.

## ShowNameTag

Not to be confused with a meta `customNameVisible` property, which fulfills a slightly different role, `showNameTag: true` toggles a mob's nametag to be shown at all. Since it defaults to false, most mobs excepting bosses do not need it included in their files.

## Meta

The `meta` property is fairly similar to `extra`, minus its child properties being reserved for mob modifiers that are not specific to Zombies.

Most meta properties can be left out from a file since they have default values.

The current child properties are:

- `customName`: All mobs should have this property. It's used for kill messages, e.g. 'Player was killed by [mob's custom name]' or 'Player killed [mob's custom name]', the latter given that the `announceKill` extra node is set to `true`. This is also the text displayed as a boss' name if the healthbar skill isn't present.

  It accepts a MiniMessage string as a value. Otherwise, it defaults to empty, meaning that a mob in its kill message etc. would just display what Minecraft calls its entity type — which is something that we want to avoid.

- `customNameVisible`: This property will not work without `showNameTag: true` enabled. As such, it's typically just bosses that have it present in their files.

  It accepts a boolean value, otherwise defaulting to `false`.

  Note: if you have `showNameTag` enabled but you never set `customNameVisible: true`, a mob's nametag will only be displayed when it's in a player's crosshair.

- `isInvisible`: This is a boolean that toggles a mob's permanent invisibility on and off. It defaults to `false` (no invisibility). This invisibility is present since the mob spawns and lasts until it dies.

- `isGlowing`: This is a boolean that toggles a mob's permanent glow effect on and off. It defaults to `false` (no glow). It's present since the mob spawns and lasts until it dies.

- `bypassEndlessScaling`: This is a boolean value that toggles whether a mob's attributes are affected by Endless scaling. It defaults to `false`, and it's usually projectiles, which are also a mob type, that have it set to otherwise.

- `ticksUntilDeath`: This is a whole number in ticks that counts down until the mob self-destructs. It's **mandatory** to include it in projectile files, as projectiles that fly out of bounds (through barriers) may not despawn otherwise, causing lag. We typically set it to 200 but it can be anything so long as it's reasonable.

### Convention

The convention for the structure of the `meta` block is the above list in order.

`customName` can use MiniMessage's "Color", "Decoration", "Reset", "Rainbow" and "Gradient" tags, and others have no functionality for this specific node. For the Color tags, you're allowed to use Minecraft's old color formats, e.g. `<blue>`, as well as hex codes, e.g. `<#dc7f54>`. You can use multiple in a single name, but exercise common sense when naming mobs — unless it's appropriate for the theme, it's better to have simpler formatting than the more complex/fancy kind.

## Extra

