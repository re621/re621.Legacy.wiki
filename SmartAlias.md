SmartAlias is a powerful tool that allows you to simplify the tagging process by inserting several pre-defined tags at once.

### Basic Usage
In order to start using aliases, you first need to define them. You can do so by opening the `RE621 Settings` window, going to the `Smart Alias` tab, and toggling the `Alias Definitions` section. The textarea within contains alias definitions in text form, with every definition on a new line. They follow the following format:  
```alias_name -> tag1 tag2 tag3```  
The `alias_name` is the value that is to be replaced by the tag group that follows the arrow `->`. For example, consider the following alias:  
```fchar -> fan_character```  
This means that if you type `fchar` into a tag editing form, it will be transformed into `fan_character`

Note that a definition can have multiple names, separated by spaced. For example, with the following alias:  
```fchar fanchar -> fan_character```  
Both `fchar` and `fanchar` will be replaced with `fan_character`.

If several definitions have the same alias name, only the very last one will be used.

### Comments

Any text that follows the hash symbol (`#`) is considered a comment and thus ignored. This can be used both inline with an alias, as well as on a separate line.

```
# this is a comment
fchar -> fan_character # inline comment
```

### Tag Grouping
Of course, simply replacing one tag with another is not very useful. SmartAlias can add multiple tags at once as a part of the tag group. For example, with the following alias:  
```blue_hail -> blue_hair blue_tail```  
The term `blue_hail`, will be replaced with `blue_hair blue_tail`.

Aliases can contain other aliases. Consider the following definitions:

```
blue_hail -> blue_hair blue_tail
red_hail -> red_hair red_tail
multi_hail -> multicolored_hair multicolored_tail
blue_red_hail -> blue_hail red_hail multi_hail
```

With these aliases, `blue_red_hail` will be replaced with `blue_hair blue_tail red_hair red_tail multicolored_hair multicolored_tail`.  
Note that the current system only supports alias chaining depth of 10, and any aliases that follow will be removed. This is not a technical limitation, but merely a protection against a recursive loop. If a use case is provided for a greater depth, this number may be increased.

### Wildcard Aliases
In the previous example, shortcut aliases have been defined for `blue` and `red` hair and tail color combinations. However, in order to support all hair and tail colors, you would have to add a new alias for every color supported by the site. This can be incredibly tedious. Thankfully, you do not have to do this, because SmartAlias supports wildcards in alias names.

A wildcard is an asterisk symbol (`*`) that indicates variable input. For example, consider the following alias:  
`*_hail -> $1_hair $1_tail`  
The alias will match any tag that ends with `_hail`, and replace it with its tag string. The value matched by the wildcard will replace the `$1` variable in the output. With the above alias, the tags `green_hail purple_hail` will be replaced with `green_hair green_tail purple_hair purple_tail`.

You can have several wildcards in the alias name, each of them corresponding to a `$` variable in the output. With this alias:  
`*_pen_* -> $1_penetrating_$2`  
The tag `male_pen_female` will be replaced with `male_penetrating_female`, and `male_pen_herm` will be replaced with `male_penetrating_herm`.

### Duplicate Tags

SmartAlias will never insert a tag that has already been added. For example, let's say that you are describing several winged characters, and you have the following alias definition:  
```*_fwings -> feathered_wings *_wings *_feathers```  
The line `white_fwings black_fwings` will result in `feathered_wings white_wings white_feathers black_wings black_feathers`.
