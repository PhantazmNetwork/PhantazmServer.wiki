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

Any of the above can be omitted from the file if unused. In that case, it's preferred to delete a property entirely instead of appending `{}` for nested properties or `[]` for lists.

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

## Mob Key