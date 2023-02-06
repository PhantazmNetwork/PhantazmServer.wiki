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

