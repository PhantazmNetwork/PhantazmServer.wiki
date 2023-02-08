# Introduction

This page describes the valid element objects that may be used when configuring shops. It will be updated as new features become available. 

Everything here assumes you have already read and understand the [general configuration guide](https://github.com/PhantazmNetwork/PhantazmServer/wiki/General-Configuration-Information). If you haven't, you should go read that first.

## Directory and File Structure
On the Minestom server, shop configuration data is stored in `./zombies/maps/[map-name]/shops`. In the client-side mod, it is stored in `./config/mapeditor/[map-name]/shops`.

As of right now, shop files can be named anything. However, it is recommended to end the filename with `.yml`, as that will ensure future compatibility with any code changes that might be made to the file loading system.

The mapeditor mod will name files after the map-origin-relative coordinates of the shop's interaction point. So if its interaction point is `(1, 5, -3)`, the file produced will be named `1_5_-3.yml`. You are free to rename these files as you see fit, as long as it ends in `.yml`.  

## Configuration file layout and data types

Each individual shop configuration file is laid out like this example:

```yml
id: name
triggerLocation: {x: 0, y: 0, z: 0} 
predicateEvaluation: ALL_TRUE
data: {}
```

The `type` field must be a *unique* `Key` representing this shop. 

`triggerLocation` is a block coordinate pointing to the "trigger" of the shop. This could be a button, regular block, or air; shops can be activated in a number of different ways as defined by their `data`. 

`predicateEvaluation` helps control when shops are able to be activated. This will be explained in more detail later.

`data` defines all configurable behavior for the shop. There is a lot that can go here, and it is explained in detail below.

### Keys
Keys are strings such as `minecraft:stone`. They consist of two components: a *namespace* and a *value*. Anything to the left of the `:` is the namespace, and anything to the right is the value. 

Keys can be specified without a namespace. If so, Phantazm will assume the key falls under the `phantazm` namespace. This way, the key `test_map` is considered the same as `phantazm:test_map`.

Keys only permit the characters `a-z` (lowercase only), a single `:` (to separate the namespace and value), `0-9`, and `_`. Additionally, the value may contain `/`, but not the namespace. 

### Vectors
Vectors are simple data types consisting of three numbers. `{x: 0, y: 0, z: 0}` references the *block coordinate* (0, 0, 0). Vectors can sometimes be decimals. Vectors that aren't decimals are referred to as block coordinates, and vectors that can be decimals are referred to as world coordinates. `{x: 0.69, y: 1.5, z: 420.69}` is an example of a world coordinate.

### Sounds
Sounds define a playable sound in Minecraft. Sounds include a type, source, volume, and pitch. They may be defined like this:

```yml
name: minecraft:entity.iron_golem.hurt
source: MASTER
volume: 1.0
pitch: 2.0
```

`source` may be any one of the following values:

* `MASTER`
* `MUSIC`
* `RECORD`
* `WEATHER`
* `BLOCK`
* `HOSTILE`
* `NEUTRAL`
* `PLAYER`
* `AMBIENT`
* `VOICE`

A sound's source determines which volume control it may be modified by.

`volume` is a number ranging from 0 to 2147483647, inclusive. It specifies the radius in which the sound may be heard. 

`pitch` is a number ranging from -1 to 1, inclusive. 

### Flags

Flags are named states that may be cleared (absent) or set (present). Flags may be set on specific players, or they may apply map-wide. Some flags have specific meaning in-game:

* `zombies.map.flag.insta_kill` causes all hits to instantly kill zombies, unless they are configured to resist instakill.

Flags are treated as keys. 

### Flag Action

This data type specifies how to modify a specific flag. It may be one of three values:

* `SET`
* `CLEAR`
* `TOGGLE`

`SET` causes the flag to be set, and unchanged if it is already set. `CLEAR` causes the flag to be cleared, and unchanged if it is already cleared. `TOGGLE` clears the flag if it is set, and sets the flag if it is unset.

### Component

Components are specially-formatted strings that can contain style information, including colors and text decorators. They might look like this:

`<red>This is a message that will be colored red in chat!`

Components are formatted according to the [MiniMessage rules](https://docs.adventure.kyori.net/minimessage/format.html#minimessage-format). To design stylized text more easily, use the [Web UI](https://webui.adventure.kyori.net/).

### Inventory Type

Inventory type is used in inventory-based user interfaces to specify what kind of inventory is opened. There are a set number of inventory types that are usable by Minecraft clients. They are listed below:

* `CHEST_1_ROW`
* `CHEST_2_ROW`
* `CHEST_3_ROW`
* `CHEST_4_ROW`
* `CHEST_5_ROW`
* `CHEST_6_ROW`
* `WINDOW_3X3`
* `ANVIL`
* `BEACON`
* `BLAST_FURNACE`
* `BREWING_STAND`
* `CRAFTING`
* `ENCHANTMENT`
* `FURNACE`
* `GRINDSTONE`
* `HOPPER`
* `LECTERN`
* `LOOM`
* `MERCHANT`
* `SHULKER_BOX`
* `SMITHING`
* `SMOKER`
* `CARTOGRAPHY`
* `STONE_CUTTER`

### Transaction modifiers
Transaction modifiers are themselves keys, like `coin_spend.shop`. Shops that give or take a certain amount of gold may have that amount modified somehow through external sources. For example, imagine a powerup that halves the cost of purchasing shops. Such a powerup would add a modifier to `coin_spend.shop`, which would reduce the cost required to purchase by 50%. There may be more than one modifier applied to a given modifier key, in which case, all of them are applied cumulatively. 

Coin modifiers are hierarchical. One could apply a modifier simply to `coin_spend`, which would apply to all modifiable transactions whose name starts with `coin_spend`. 

Shops can use their own arbitrary coin modifiers, which may interact with other shops, powerups, or perks, assuming the names match. 

Here are some some standard modifiers that are built into the code:

* `coin_gain`: common root modifier for all transactions that should increase coin count
* `coin_gain.mob`: modifier for coins gained from shooting mobs in Zombies
* `coin_gain.window`: modifier for coins gained from repairing windows in Zombies

* `coin_spend`: common root modifier for all transactions that should decrease coin count
* `coin_spend.doors`: modifier for coins spent to open Zombies doors
* `coin_spend.shop`: modifier for coins spent to purchase Zombies shops

It is recommended, though not strictly required, to begin custom modifier names with either `coin_gain` or `coin_spend`, if the player is meant to gain or lose coins, respectively. This is so that modifiers registered to either name may apply globally, as intended. However, if you do not wish for these "global" coin modifiers to apply to your shop, you can start the modifier name with something else.

If you don't want any modifiers to apply, use the modifier `none`. You should also avoid adding any modifiers to `none`, either directly or through inheritance, like `none.something`. 

### Ticks
When it is necessary to measure time, Phantazm uses ticks. A tick is defined as 1/20th of a second. The game, when running at normal speed, processes incremental logic at a rate of 20 ticks per second. This is in line with the standard vanilla Minecraft server.

## Shop data model

Shops are composed of three kinds of conceptual building blocks: *displays, interactors, and predicates*. These components interact to define the shop's behavior. 

### Displays

Displays define any visual effects a shop might need. This could include holograms to display text, a floating item (possibly with animations), or some other effect. 

### Interactors

Interactors define what a shop *does* once it is activated. This might include giving the player a new weapon, upgrading an existing weapon, activating power, displaying a GUI with more options, or something else entirely. There are two sets of interactors: those called on interaction failure, and those called on interaction success. Some useful interactions to call on failure might be playing a sound or sending a message to indicate that the shop wasn't activated, and why.

Shops can be configured to accept a variety of different interaction types. These include right-clicking, colliding, and inventory clicking. The latter is only useful for GUI-based shops. Interaction types have names. The predefined names (i.e. the ones used by Phantazm) are as follows:

**Right-click:** `zombies.map.shop.interaction.right_click_block`\
**Inventory click:** `zombies.map.shop.interaction.click_inventory`\
**Collide:** `zombies.map.shop.interaction.collide`

### Predicates

A shop's predicates are used to determine if a shop was successfully activated. A simple predicate would be only letting a player upgrade their weapon if they have enough gold to do so. If a shop's predicates "fail", the shop's failure interactors will be called; otherwise, the success interactors will be called.

The `predicateEvaluation` field controls how multiple predicates are evaluated when determining if a shop should successfully or unsuccessfully interact. It may be set to one of two values:

* `ALL_TRUE`
* `ANY_TRUE`

If it is set to ALL_TRUE, then *every* predicate must succeed in order for the shop to call its success interactors. If it is set to ANY_TRUE, then only *one* predicate needs to succeed for this to happen.

### Setup

Each shop can have any number of predicates, interactors, and displays. They can be defined in the `data` field like this:

```yml
data: 
  predicates: [
    # predicates
  ]
  successInteractors: [
    # interactors to be called on success
  ]
  failureInteractors: [
    # interactors to be called on failure
  ]
  displays: [
    # shop displays
  ]
```

Each individual predicate, interactor, or display is a comma-separated set of entries which include an identifying name and configuration data. Usable predicate/interactor/display types are described below.

## Predicate Types

### UUIDPredicate

**Name**: `zombies.map.shop.predicate.uuid`\
**Fields**: `uuids` (string list), `blacklist` (boolean)\
**Example**:
```yml
type: zombies.map.shop.predicate.uuid
uuids: [
  "6458e77a-f565-4374-9de7-c2a20be572f3",
  "41d2c3c1-8003-48e5-86da-ff8899a58dcd"
]
blacklist: false
```

**Description**: This predicate will only succeed if the player satisfies the filter. The filter can act as a whitelist or a blacklist. If the filter is a whitelist (i.e. `blacklist` field is set to false), the UUID of the player activating the shop must be defined in the list. If the filter is a blacklist, the UUID of the player activating the shop must NOT be defined on the list. 

### TypePredicate 

**Name**: `zombies.map.shop.predicate.type`\
**Fields**: `types` (string list), `blacklist` (boolean)\
**Example**:
```yml
type: zombies.map.shop.predicate.type
types: [
  "zombies.map.shop.interaction.right_click_block",
  "zombies.map.shop.interaction.collide"
]
blacklist: false
```

**Description**: This predicate succeeds only if the interaction type satisfies the filter. A shop that should only be activated by right-clicking on its trigger point would want to whitelist the `zombies.map.shop.interaction.right_click_block` interaction type.

### StaticCostPredicate 

**Name**: `zombies.map.shop.predicate.static_cost`\
**Fields**: `cost` (integer), `modifierType` (string)\
**Example**:
```yml
type: zombies.map.shop.predicate.static_cost
cost: 1000
modifierType: coin_spend.shop
```

**Description**: A predicate that requires the player to have enough coins to afford the given cost. The amount required may be dynamically modified according to `modifierType`. 

### PlayerStatePredicate
**Name**: `zombies.map.shop.predicate.player_state`\
**Fields**: `states` (key list), `blacklist` (boolean)\
**Example**:
```yml
type: zombies.map.shop.predicate.player_state
states: [ phantazm:zombies.player.state.alive ]
blacklist: false
```

**Description**: A predicate that requires the activating player to have a certain *player state*. Players may be in only one state at a time. There are four states built into the game:

* `zombies.player.state.alive`: the state used by living players
* `zombies.player.state.knocked`: the state used by players who have been knocked down and have yet to be revived
* `zombies.player.state.dead`: the state used by players whose revive timer elapsed and have thus "died", but are still in the game as a spectator
* `zombies.player.state.quit`: the state used by players who left the game

Most shops will want to only activate for living players, by whitelisting `zombies.player.state.alive`. 

### PlayerFlagPredicate
**Name**: `zombies.map.shop.predicate.player_flag`\
**Fields**: `flag` (key), `requireAbsent` (boolean)\
**Example**:
```yml
type: zombies.map.shop.predicate.player_flag
flag: phantazm:insta_kill
requireAbsent: false
```

**Description**: This predicate checks for a *flag* on the activating player. A flag is a named condition that may be either absent or present. If the predicate's `requireAbsent` setting is `false`, the activating player must have `flag` present when they activate the shop. If `requireAbsent` is `true` instead, this logic is inverted: the player must *not* have the flag present when they activate the shop, if the predicate is to succeed.

Currently, there are no built-in flags. Custom, arbitrary flags may be set by shop interactors, powerups, or other conditions. 

### MapFlagPredicate
**Name**: `zombies.map.shop.predicate.map_flag`\
**Fields**: `flag` (key), `requireAbsent` (boolean)\
**Example**:
```yml
type: zombies.map.shop.predicate.map_flag
flag: phantazm:insta_kill
requireAbsent: false
```

**Description**: Works identically to `PlayerFlagPredicate`, except the map's flags are checked instead. Map flags apply map-wide and are not player specific.

### EquipmentSpacePredicate
**Name**: `zombies.map.shop.predicate.equipment_space`\
**Fields**: `equipmentKey` (key), `groupKey` (key), `allowUpgrade` (boolean), `mustHoldItemToUpgrade` (boolean), `allowDuplicates` (boolean), `upgradePath` (string), `equipmentPredicatePath` (string)\
**Example**:
```yml
type: zombies.map.shop.predicate.equipment_space
equipmentKey: pistol
groupKey: inventory.group.gun
allowUpgrade: false
mustHoldItemToUpgrade: true
allowDuplicates: false
upgradePath: ./upgrade
equipmentPredicatePath: ./predicate

upgrade:
    type: zombies.map.shop.upgrade_path.linear
    upgrades: [ level0, level1 ]

predicate:
    type: zombies.map.shop.equipment_predicate.upgrade_cost
    baseCost: 500
    upgradeCosts:
        - key: level1
          value: 100
    modifier: coin_spend.shop
```

**Description**: This predicate is used specifically to check if a player has room in their inventory to take a specific piece of equipment, or to upgrade that equipment. Equipment may be guns, perks, skills, or something else entirely, and is generally (though not necessarily) usable via the hotbar.

The `equipmentKey` field specifies the kind of equipment. The `groupKey` field specifies what *inventory group* to attempt to add the equipment to, if upgrading it instead is not possible. Available inventory groups are:

* `inventory.group.gun`
* `inventory.group.perk`
* `inventory.group.skill`

`allowUpgrade` controls whether or not to check for upgrades when determining if the player's inventory may accept the equipment. If it is false, upgrades will not be taken into consideration.

The `mustHoldItemToUpgrade` field causes the predicate to only check if it is possible to upgrade the equipment *if* the player is currently holding equipment of the right type; i.e. In the example above, it would only be possible to upgrade pistol if the player was actually holding it.

The `allowDuplicates` field will cause the predicate to fail if no upgrades are possible, and the player already has the equipment.

`upgradePath`, and `zombies.map.shop.upgrade_path.linear`, specify possible upgrades for the equipment that can be obtained from this shop. For example, a pistol currently at `level0` would be able to upgrade to `level1` from this shop, but if it were at `level1` already, no additional upgrades are possible here. Note that it is allowed for equipment to have multiple, separate possible upgrade choices. 

Finally, `equipmentPredicate` specifies an additional, special condition to be checked if it is determined by this predicate that the equipment seems to be obtainable. The example shows `zombies.map.shop.equipment_predicate.upgrade_cost`, which can be used to establish coin costs for upgrade (or base) levels of equipment. The predicate may only succeed if `equipmentPredicate` also succeeds. It is explained in detail below.

### EquipmentCostPredicate
**Name**: `zombies.map.shop.equipment_predicate.upgrade_cost`\
**Fields**: `types` (key list), `upgradeCosts` (map key -> int), `requireAbsent` (map key -> int), `modifier` (key)\
**Example**:
```yml
type: zombies.map.shop.equipment_predicate.upgrade_cost
baseCost: 500
upgradeCosts:
    - key: level1
      value: 100
modifier: coin_spend.shop
```

**Description**: This is a special predicate which may only be used in combination with `zombies.map.shop.predicate.equipment_space`. Once it is determined that a player has room for a specified piece of equipment, this predicate is queried to determine if it may upgrade (or purchase) the equipment based on the amount of coins a player has.

`baseCost` is the cost of purchasing the equipment outright. This is used as the cost when the player has space for the equipment, and does not already have it (they are not upgrading). 

`upgradeCosts` determines the cost of acquiring each level that should be obtainable from this shop via *upgrading* (that is, the player already has an equipment of that type, and is upgrading it). 

`modifier` is the transaction modifier that should be applied to the transaction in order to determine affordability. 

### InteractingPredicate
**Name**: `zombies.map.shop.predicate.interacting`\
**Fields**: `delegatePath` (string), `interactorPaths` (string list)\
**Example**:
```yml
type: zombies.map.shop.predicate.interacting
delegatePath: ./someOtherPredicate
interactorPaths: [ ./someInteractor ]

someOtherPredicate:
    #...

someInteractor:
    #...
```

**Description**: A predicate which delegates to another predicate, pointed to by `delegatePath`. If the delegate predicate succeeds, the list of interactors is activated, and this predicate succeeds. Otherwise, the interactors are not called.

## Logic Predicates

Logic predicates are special predicates whose result depends on those of one or more additional predicates. 

### AndPredicate
**Name**: `zombies.map.shop.predicate.and`\
**Fields**: `paths` (string list)\
**Example**: 
```yml
type: zombies.map.shop.predicate.and
shortCircuit: false
paths: [ ./someOtherPredicate1, ./someOtherPredicate2 ]

someOtherPredicate1:
    #...

someOtherPredicate2:
    #...
```

**Description**: This predicate will only succeed if all of its dependent predicates also succeed. If `shortCircuit` is true, as the dependent predicates are evaluated in order, if one evaluates to false, the remaining ones *will not be evaluated*.

### OrPredicate
**Name**: `zombies.map.shop.predicate.or`\
**Fields**: `paths` (string list)\
**Example**: 
```yml
type: zombies.map.shop.predicate.or
shortCircuit: false
paths: [ ./someOtherPredicate1, ./someOtherPredicate2 ]

someOtherPredicate1:
    #...

someOtherPredicate2:
    #...
```

**Description**: This predicate will only succeed if at least one of its dependent predicates succeeds. If `shortCircuit` is true, as the dependent predicates are evaluated in order, if one evaluates to true, the remaining ones *will not be evaluated*.

### XorPredicate
**Name**: `zombies.map.shop.predicate.xor`\
**Fields**: `paths` (string list)\
**Example**: 
```yml
type: zombies.map.shop.predicate.xor
shortCircuit: false
paths: [ ./someOtherPredicate1, ./someOtherPredicate2 ]

someOtherPredicate1:
    #...

someOtherPredicate2:
    #...
```

**Description**: This predicate will only succeed if exactly one of its dependent predicates succeeds. If `shortCircuit` is true, as the dependent predicates are evaluated in order, if more than one predicate evaluates to true, remaining predicates are not evaluated.

### NotPredicate
**Name**: `zombies.map.shop.predicate.not`\
**Fields**: `predicate` (string)\
**Example**: 
```yml
type: zombies.map.shop.predicate.not
predicate: ./someOtherPredicate1 

someOtherPredicate1:
    #...
```

**Description**: This predicate will only succeed if its dependent predicate fails, and vice-versa.

## Interactors

While predicates *test* some condition, interactors are responsible for performing actions. 

### PlaySoundInteractor
**Name**: `zombies.map.shop.interactor.play_sound`\
**Fields**: `sound` (sound), `broadcast` (boolean)\
**Example**: 
```yml
type: zombies.map.shop.interactor.play_sound
sound: 
    name: minecraft:entity.arrow.hit_player
    source: MASTER
    volume: 1.0
    pitch: 1.0
broadcast: false
```

**Description**: This interactor plays a specific sound. If `broadcast` is false, the sound is played at the player's location. If true, it is played world-wide.

### PlayerFlaggingInteractor
**Name**: `zombies.map.shop.interactor.player_flagging`\
**Fields**: `flag` (key), `action` (flag action)\
**Example**: 
```yml
type: zombies.map.shop.interactor.player_flagging
flag: zombies.map.flag.insta_kill
action: SET
```

**Description**: This interactor is used to set, clear, or toggle a specific flag on the player who activates this shop. 

### OpenGuiInteractor
**Name**: `zombies.map.shop.interactor.open_gui`\
**Fields**: `title` (component), `inventoryType` (inventory type), `guiItems` (string list), `dynamic` (boolean)
**Example**:
```yml
type: zombies.map.shop.interactor.open_gui
title: <red>This is a title!
inventoryType: CHEST_3_ROW
guiItems: [ ./exampleItem ]
dynamic: false

exampleItem:
    type: zombies.map.shop.gui.click_handler.interacting
    clickType: LEFT_CLICK
    blacklist: false
    updatingItem: ./item
    clickInteractor: ./interactor

    item:
        type: zombies.updating_item.static
        item: '{id:"stone",Count:1}'

    interactor:
        type: zombies.map.shop.interactor.messaging
        messages: [ '<red>You clicked on the stone block!' ] 
```

**Description**: This interactor opens up an inventory-based GUI for the interacting player. It can be used as the basis to design a typical Zombies team machine. The above example uses a few additional elements `zombies.updating_item.static` and `zombies.map.shop.interactor.messaging`, which you can read about below.

The `title` parameter specifies the title of the inventory, which is displayed in the upper-left corner. 

The `inventoryType` parameter specifies what kind of inventory is opened. 

`guiItems` is a list of paths to the (interaction-capable?) items present in the user interface.

`dynamic` specifies whether or not the shop should support animated items. It should be set to `false` if there are no animated items in use.

### MessagingInteractor
**Name**: `zombies.map.shop.interactor.messaging`\
**Fields**: `messages` (component list), `broadcast` (boolean)\
**Example**: 
```yml
type: zombies.map.shop.interactor.messaging
messages: 
    - '<red>This is the first message, and is red'
    - '<green>This is the second message, and is green'
broadcast: false
```

**Description**: If `broadcast` is false, this interactor will send the messages specifically to the activating player. Otherwise, every player in the world will receive the messages. Each individual message is sent on a separate line.

### MapFlaggingInteractor
**Name**: `zombies.map.shop.interactor.map_flagging`\
**Fields**: `flag` (key), `action` (flag action)\
**Example**: 
```yml
type: zombies.map.shop.interactor.map_flagging
flag: zombies.map.flag.insta_kill
action: SET
```

**Description**: Works the same as `zombies.map.shop.interactor.player_flagging`, but the flag is applied or cleared globally to or from the entire map, not just the activating player. 

### DelayedInteractor
**Name**: zombies.map.shop.interactor.delayed
**Fields**: `targetPath` (string), `delayTicks` (integer), `resetOnInteract` (boolean
**Example**: 
```yml
type: zombies.map.shop.interactor.delayed
targetPath: ./target
delayTicks: 20
resetOnInteract: false

target: 
    type: zombies.map.shop.interactor.messaging
    messages: [ 'This message will be received by the activating player after a 1-second delay.' ]
    broadcast: false
```

**Description**: This interactor activates another interactor after a set delay. If `resetOnInteract` is true, receiving another interaction during the delay period will cause the interactor to reset the cooldown; otherwise, the new interaction will be ignored. 

### DeductCoinsInteractor

**Name**: zombies.map.shop.interactor.deduct_coins
**Fields**: `cost` (integer), `modifierType` (key)
**Example**: 
```yml
type: zombies.map.shop.interactor.deduct_coins
cost: 100
modifierType: coin_spend
```

**Description**: This modifier will remove some coins from the activating player, after applying any present modifiers added to the given `modifierType`. If `cost` is negative, coins will be added instead.