# Skills
## Introduction

All skills belong to the `skills` list in a mob's config file, and can be each other's delegate (child) given that the parent skill allows for it.

Much like other configs, the child nodes of their respective blocks can be in any order, but understand that the form a skill appears in on this page is the convention. The convention for the ordering of the `skills` list itself is determined by the trigger, but more on that in its respective section.

Skills are defined in the `type` property of each `skills` member.

## Skill Triggers

One essential part of all skills is defining their triggers, i.e. _why_ they're being executed. It's defined by the `trigger` property that is, by convention, always the first property underneath a skill's `type`.

All skills need some kind of trigger, but not all skills need the `trigger` property; some skills can be activated by other skills, some skills are triggers themselves (including their own).

This is an example of a skill with a trigger, which plays the thunder sound when the mob spawns:
```yml
  - type: mob.skill.play_sound
    trigger: SPAWN
    selector:
      type: mob.selector.self
    sound: { name: 'minecraft:entity.lightning_bolt.thunder', source: PLAYER, volume: 100.0, pitch: 1.0 }
```