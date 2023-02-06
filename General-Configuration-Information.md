# Introduction

In Phantazm, many gameplay aspects are *configurable*, that is, they are defined by a set of human-readable configuration files. This approach is preferable to baking such details into the code, as it becomes possible for anyone with access to the files to adjust values easily, without needing specialized skills.

## Basic YAML

Configuration files can exist in a number of different formats. The format used for most Phantazm configuration is called YAML, which is a recursive acronym meaning "YAML Ain't Markup Language". YAML files end in either `.yml` or `.yaml`.

```yml
lineOfText: "This is a line of text in YAML"
lineOfText2: You can write text without quoting it, unless you use certain special characters!
listOfValues: [ this is the first value, this is the second value ]
number: 100
subConfiguration:
    subValue: 10
    subText: this is a bit of nested configuration
listOfObjects:
    - name: This is the first in a list of objects!
      value: 10

    - name: This is the second in a list of objects!
      value: 11
```

The core concept of YAML (or any configuration format for that matter) is the *key-value pair*, which can be thought of as some arbitrary value (a bit of text, a number, a list of values, more key-value pairs, etc.) that is associated with a single *key*, acting as its name. 

The key is separated from the value by a colon `:` character. For example:

```yml
isInstaKill: true
```

Here, the key (name) `isInstaKill` is associated with the value `true`. One rule to keep in mind: you (normally) *can't* have two identical keys in the same indentation level, like below:

```yml
isInstaKill: true
isInstaKill: false
```

Your keys also shouldn't contain spaces. By convention, keep the first letter of the key lowercase, with the first letter of each subsequent word uppercase. 

Lists of values are defined using square brackets `[` and `]`. 

```yml
playersInGame: [ "Steank", "TachibanaYui", "Typhoon_Alex" ]
```

Keys can point to additional blocks of configuration. This is used to categorize and organize related groups of values. For example:

```yml
powerupStates:
    instaKill: true
    doubleGold: true
    extraHealth: false

livingPlayers: [ "Steank", "TachibanaYui", "Typhoon_Alex" ]
```

"Blocks of configuration" are also referred to in this documentation as *objects*. You can have *lists* of objects, too: 

```yml
players:
    - name: "Steank"
      coins: 1000
      isAlive: true

    - name: "TachibanaYui"
      coins: 1000
      isAlive: true

    - name: "Typhoon_Alex"
      coins: 1000
      isAlive: false
```

Note the presence of a `-` character before the first key-value pair in every configuration block. This indicates the block is a member of a list. Therefore, it's acceptable for the keys `name`, `coins`, and `isAlive` to be repeated, even though they are the same indentation level, since they are actually all in their own separate blocks. However, the following example is *not* valid:


```yml
players:
    - name: "Steank"
      coins: 1000
      isAlive: true

    - name: "TachibanaYui"
      coins: 1000
      coins: 2000
      isAlive: true

    - name: "Typhoon_Alex"
      coins: 1000
      isAlive: false
```

The second entry in the list has the `coins` key twice, which is not allowed.

Finally, YAML configuration has the concept of *comments*. Comments are notes you may leave for yourself or others to clarify what something is doing. Comments are indicated with a `#` character, and cause everything after the symbol to be ignored by the computer. You are encouraged to leave descriptive comments whenever possible!

```yml
# This configuration file defines how many coins Steank has!
# This is an example to indicate how to use YML, and isn't possible to use for an actual Zombies map.
name: "Steank" # The player's name
coins: 1000 # How many coins they have
isAlive: true # Whether or not they're alive
```

This concludes the basic knowledge you'll need to understand how YML files are structured. However, you should know that the format features some more advanced concepts that won't be covered here. It also has some pitfalls, which the next section will show you how to mitigate.

## YAML Pitfalls

Most of the "issues" with YAML center around two concepts: indentation, and how text values are handled. We'll cover each of them in turn, and demonstrate how to avoid running into problems when designing configuration.

### Indentation

Most YAML documents, except for the most simple, will make some use of nested configuration blocks, like below:

```yml
equipmentName: pistol
stats: # Stats defines a nested configuration block
    reloadTime: 10
    maxAmmo: 50
    maxClip: 16
```

When working with these, is it *extremely important* to keep the indentation consistent. Take the below example:

```yml
equipmentName: pistol
stats: # Stats defines a nested configuration block
    reloadTime: 10
    maxAmmo: 50
   maxClip: 16 # maxClip is less indented than its neighbors, so this file won't work!
```

Indented key-value pairs should have exactly 4 spaces before them, per each level of indentation needed. However, there is one exception to this, when lists of blocks are involved:

```yml
players:
    - name: "Steank" 
      coins: 1000
      isAlive: true

    - name: "TachibanaYui"
      coins: 1000
      coins: 2000
      isAlive: true

    - name: "Typhoon_Alex"
      coins: 1000
      isAlive: false
```

When defining these, include 4 spaces before the `-` symbol, then a single additional space, then the key-value pair. Subsequent key-value pairs in the same block should be aligned with the first. 

### Handling of text values

Throughout this tutorial, text has been shown both *with* and *without* quotes `"` or `'`. This is arbitrary. in YAML, you can define text either way. However, there are certain problems that can occur if you do not quote text. For one, if your text consists of entirely numerical digits, the computer will assume you mean to define a *number* rather than some text that happens to contain a number. 

```yml
name: 123456 # Interpreted as the number 123456! This can cause issues
```

To fix this, put the value in quotes:

```yml
name: "123456" # This will be read as text, not a number, so we're good
```

Of course, if you're defining something like the amount of ammo a gun has, you will *want* your values to be interpreted as numbers, and so you should leave the quotes off. 

In addition to numbers, there are other problematic values to watch out for when writing text. These include: 

* `true`, `false`, `yes`, and `no`
* Text containing special values at the start of the text, like `@`, `:`, and **many** others not listed here
* Text containing `"` or `'`

As you can see, there's a lot of caveats to consider. However, a simple solution is to just quote all text using *single quotes*, like this:

```yml
text: 'This is a quoted string! It can contain special characters, "even quotation marks"'
```

If you want the text to contain a single quote, just type two of them together: `''`. Each pair of quotes inside of some text will be read as only one that is part of the string.

### Summary

* Configuration files consist of key-value pairs.
* Key-value pairs consist of a name and a value. 
* Keys start with lowercase values, shouldn't contain spaces, and are separated from the value using a `:`
* Values can be 