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
  fallTolerance: 2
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

The `type` property is frequently used across an average mob file, but its purpose depends on the property it's nested under. The root-level `type` determines the entity type that spawns, and it must point to a [single, valid Minecraft resource location for an entity](https://minecraft.wiki/w/Java_Edition_data_values#Entities), including the `minecraft:` prefix at the beginning.

For example, to make your mob a zombie, you would use `type: minecraft:zombie`.

Without this property, the file isn't valid. It has no default and each mob must be associated with an entity type.

## Pathfinding