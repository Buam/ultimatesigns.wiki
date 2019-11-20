## Custom Variables
In the config.yml file there is a configuration section called `variables`:
```yaml
# Custom variables. Can be used on signs and in commands (for example: [example])
variables:
  example:
    value: "&aUltimate&1Signs"
```

You can add more keys like `example` and specify their value. The value supports text ("text") and Integers (1).

## Variable Aliases
There is another file called `aliases.yml` where you can specify a list of aliases for each variable. This is the standard file:
```yaml
# A list of strings for each variable which can be used instead of that variable (useful if variables don't fit on signs because of their length)
aliases:
  player:
    - p
  displayname:
    - dn
  world:
    - w
  balance:
    - b
```
This is mainly used because variables often don't fit because of the text on signs having a character limit. 