## Usage 

A `<subst>` tag is used like in the following example:
```xml
<subst>
    <add rend="some_value">text</add>
    <del rend="other_value">text</del>
<subst>
```

The `<add>` tag will always appear before `<del>` tag.

## Default attributes
* For `<add>`, `rend="overwriting"`
* For `<del>`, `rend="erasure"`

## `rend` types of child nodes
* ### `rend` types of `<add>`
  * `"overwriting"` (default)
* ### `rend` types of `<del>`
  * `"scratchout"`
  * `"strikethrough"`
  * `"overwriting"`
  * `"erasure"` (default)


## In Find and Replace
* To find all `<subst>` with `<del>` in front of `<add>`:
```regexp
<subst>\s*<del ([\s\w="-]+)>(.+)</del>\s*<add ([\s\w="-]+)>(.*)</add>\s*</subst>
```