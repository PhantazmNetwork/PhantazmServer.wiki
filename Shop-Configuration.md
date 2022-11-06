## Directory Structure
On the Minestom server, shop configuration data is stored in `./zombies/maps/[map-name]/shops`. In the client-side mod, it is stored in `./config/mapeditor/[map-name]/shops`.

## Configuration file layout and data types

Each individual shop configuration file is laid out like this example:

```yml
id: 'name'
triggerLocation: {x: 0, y: 0, z: 0} 
predicateEvaluation: ALL_TRUE
data: {}
```

The `id` field must be a *unique* `Key` representing this shop. 

`triggerLocation` is a block coordinate pointing to the "trigger" of the shop. This could be a button, regular block, or air; shops can be activated in a number of different ways as defined by their `data`. 

`predicateEvaluation` helps control when shops are able to be activated. This will be explained in more detail later.

`data` defines all configurable behavior for the shop. There is a lot that can go here, and it is explained in detail below.

### Keys
Keys are strings such as `minecraft:stone`. They consist of two components: a *namespace* and a *value*. Anything to the left of the `:` is the namespace, and anything to the right is the value. 

Keys can be specified without a namespace. If so, Phantazm will assume the key falls under the `phantazm` namespace. This way, the key `test_map` is considered the same as `phantazm:test_map`.

Keys only permit the characters `a-z` (lowercase only), a single `:` (to separate the namespace and value), `0-9`, and `_`. Additionally, the value may contain `/`, but not the namespace. 

### Vectors
Vectors are simple data types consisting of three numbers. `{x: 0, y: 0, z: 0}` references the *block coordinate* (0, 0, 0). Vectors can sometimes be decimals. Vectors that aren't decimals are referred to as block coordinates, and vectors that can be decimals are referred to as world coordinates. `{x: 0.69, y: 1.5, z: 420.69}` is an example of a world coordinate.

## Shop data model

Shops are composed of three kinds of conceptual building blocks: *displays, interactors, and predicates*. These components interact to define the shop's behavior. 

### Displays

Displays define any visual effects a shop might need. This could include holograms to display text, a floating item (possibly with animations), or some other effect. 

### Interactors

Interactors define what a shop *does* once it is activated. This might include giving the player a new weapon, upgrading an existing weapon, activating power, displaying a GUI with more options, or something else entirely. There are two sets of interactors: those called on interaction failure, and those called on interaction success. Some useful interactions to call on failure might be playing a sound or sending a message to indicate that the shop wasn't activated, and why.

### Predicates

A shop's predicates are used to determine if a shop was successfully activated. A simple predicate would be only letting a player upgrade their weapon if they have enough gold to do so. If a shop's predicates "fail", the shop's failure interactors will be called; otherwise, the success interactors will be called.

### Setup

Each shop can have any number of predicates, interactors, and displays. They can be defined in the `data` field like this:

```yml
data: 
  predicates: [
    # predicates
  ]
  successInteractors: [
    # interactors be be called on success
  ]
  failureInteractors: [
    # interactors be be called on failure
  ]
  displays: [
    # shop displays
  ]
```

Each individual predicate, interactor, or display is a comma-separated set of entries which include an identifying name and configuration data.