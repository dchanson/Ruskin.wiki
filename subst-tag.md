## Usage 

A `<subst>` tag is used like in the following example:
```xml
<subst>
    <add rend="some_value">text</add>
    <del rend="other_value">text</del>
<subst>
```

The `<add>` tag will always appear before `<del>` tag.

## `rend` types of child nodes
* ### `rend` types of `<add>`
  * `"overwriting"`
* ### `rend` types of `<del>`
  * `"scratchout"`
  * `"strikethrough"`
  * `"overwriting"`


## In Find and Replace
* To find all `<subst>` with `<del>` in front of `<add>`:
```regexp
<subst>\s*<del [\s\w="-]+>.+</del>\s*<add [\s\w="-]+>.*</add>\s*</subst>
```