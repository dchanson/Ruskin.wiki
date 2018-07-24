## Usage 

A `<subst>` tag is used like in the following example:
```xml
<subst>
    <add rend="some_value">text</add>
    <del rend="other_value">text</del>
<subst>
```

The `<add>` tag must always appear before `<del>` tag.

## `<add>` node
* `rend`: How to render this node
  * `""` (default)
  * `"overwriting"`
  * `"linenumber-right-JR"`
  * `"linenumber-left-JR"`
  * `"counterclockwise"`
  * `"clockwise"`
* `place`: 
  * `"above"`
  * `"below"`
  * `"margin"`
  * `"right"`
  * `"margin-left"`
  * `"margin-right"`
  

## `<del>` node
* `rend`:
  * `""` (default)
  * `"scratchout"`
  * `"strikethrough"`
  * `"erasure"`
  * `"underline"` 


## In Find and Replace
* To find all `<subst>` with `<del>` in front of `<add>`:
```regexp
<subst>\s*<del ([\s\w="-]+)>(.+)</del>\s*<add ([\s\w="-]+)>(.*)</add>\s*</subst>
```