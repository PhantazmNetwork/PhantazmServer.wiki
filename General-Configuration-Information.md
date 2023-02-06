# Introduction

In Phantazm, many gameplay aspects are *configurable*, that is, they are defined by a set of human-readable configuration files. This approach is preferable to baking such details into the code, as it becomes possible for anyone with access to the files to adjust values easily, without needing specialized skills.

Configuration files can exist in a number of different formats. The format used for most Phantazm configuration is called YML. It looks something like this:

```yml
lineOfText: "This is a line of text in YML"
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

The core concept of YML (or any configuration format for that matter) is the *key-value pair*, which can be thought of as some arbitrary value (a bit of text, a number, a list of values, more key-value pairs, etc.) that is associated with a single *key*, acting as its name. For example:

```yml
isInstaKill: true
```

Here, the key (name) `isInstaKill` is associated with the value `true`. One rule to keep in mind: you *can't* have two identical keys in the same indentation level, like below:

```yml
isInstaKill: true
isInstaKill: false
```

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

