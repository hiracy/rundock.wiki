
# Scenario YAML Structure

Rundock uses [Structured](http://www.yaml.org/spec/1.2/spec.html#id2760395) YAML File.
That has the following sections.

1. [Scenario Section](https://github.com/hiracy/rundock/wiki/Scenario-Scenario)
2. [Node Information Section](https://github.com/hiracy/rundock/wiki/Scenario-Nodeinfo)
3. [Task Section](https://github.com/hiracy/rundock/wiki/Scenario-Task)
4. [Hook Section](https://github.com/hiracy/rundock/wiki/Scenario-Hook)

#### Omit Section

You can be omitted sections below the Node Information.

 - full sections

```
:
[scenario section]
:
---
:
[node infomation section]
:
---
:
[task section]
:
---
:
[hook section]
:
---
```

 - minimam sections

```
:
[scenario section with real hostname]
:
```

# Hostgroup YAML Structure

Hostgroup file is an alias of configuration up to the node information section.

It's used to complement the rundock-ssh.