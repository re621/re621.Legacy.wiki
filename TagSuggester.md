TagSuggester is a useful tool that recommends tags to be added to a post during the upload process, based on the tags that are already there.

### File-based suggestions

Some tags are suggested based on the information derived from the file itself.  
It works best when uploading from a URL, and will suggest the following tags:

* Year (ex. `2021`). Based on the file's creation date, and may not be accurate
* Image ratio (ex. `2:3`). Must match exactly, does not round to the closest value.
* Filesize (ex. `huge_filesize`). Self-explanatory.

### Customizable suggestions

These suggestions can be modified, or added to, depending on your needs.  
It is strongly recommended to edit this list in a separate program, like a Notepad++ or Atom, validate the resulting JSON, and only then paste it into the settings. There is little validation built into the script itself.

#### The Basics
The base element is an object, and all suggested tags must be listed as its parameters.
For example:

```
{
 "butt": { "has": "presenting_hindquarters" },
 "paws": { "has": "claws" }
}
```

Multiple tags can be specified within the parameter, separated by a pipe (`|`) character.
In that case, all of these tags will be presented to the user if the conditions match.
```
{
 "erection|flaccid|half-erect": {
  "has": "REGEXP:/penis|penile/",
  "not": [
   "erection",
   "flaccid",
   "half-erect"
  ]
 }
}
```

Note that by default, the tag will not be suggested if it has already been added by the user. However, with the pipe-separated tags, you must explicitly exclude all of them in the `not` block (see below for more information).

#### Conditions

There are several ways to specify under which conditions a tag should be suggested.  
The most basic one is a `has` block. For example:
```
{
 "paws": { "has": "claws" }
}
```
In this case, the `paws` tag will be suggested if the `claws` tag is present.

Alternatively, the value of the `has` block can be an array. In order for the tag to be suggested, all of the tags listed within that block have to be present already. For example:
```
{
  "penile_masturbation": { "has": ["penis", "masturbation"] }
}
```
The `penile_masturbation` tag will be added if the post already has the `penis` and `masturbation` tags.

Regular expressions can also be used, both normally and within the array. These expressions must be prefixed with `REGEXP:`, or they will be treated as normal strings.
```
{
 "non-mammal_breasts": {
  "has": [
   "breasts",
   "REGEXP:/^(reptile|lizard|marine|avian|arthropod|flora_fauna|insect)$/"
  ]
 }
}
```
You can mix and match strings and regular expressions within an array.

#### NOT block

The tags listed in the `not` block must not be present, or the suggestion will not be proposed.
For example:
```
{
 "nipples": {
  "has": "REGEXP:/^(breasts|teats)$/",
  "not": [
   "featureless_breasts",
   "clothed"
  ]
 }
}
```
The same principles apply here as with the `has` block.

#### Match Count

If the `matchCount` parameter is specified, and is set to a number greater than 1, the `has` block begins working slightly differently.
Unlike with the default behavior, where the post must have all of the tags specified in the `has` block, the suggestion will now be proposed if the number of matched tags is equal or exceeds the `matchCount` parameter.
Naturally, the `has` block must be an array for this to work. In all other cases, the match count is ignored.

### Performance

Please, be careful when writing new tag suggestions.
When the user stops adding tags (or just stops typing), the script iterates over every single suggestion to check if it is applicable.

The exact tag matches are fairly performant. Regular expressions are slightly worse. Having multiple tags to check for increases the workload even more.