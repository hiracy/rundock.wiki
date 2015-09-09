
# Scenario Section

The scenario section, you can write the flow of the target and its processing.

# structure

```
- target: <target_name>
  <operation_name>:
    <operation_content>
  <operation_name>:
    :
  hook:
    - <hook_name>
      :
- target: <target_name>
  :
```

[sample]

```
- target: 192.168.10.11
  command:
    - hostname
    - cp /tmp/aaa /var/tmp/aaa
- target: anyhost-01
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
```

# detail

## target

- Type:  Array&#x3008;Hash&#x3009;
- Requied: true

Specify in order from the top of the unit of processing.

### &#x3008;target_name&#x3009;

- Type:  String
- Requied: true

Specify [target](https://github.com/hiracy/rundock/wiki/Scenario-TargetInfo) or **resolvable hostname or real ip address**.

## &#x3008;operation_name&#x3009;

- Type:  Array&#x3008;Hash&#x3009;
- Requied: false

Specify [built-in operations](https://github.com/hiracy/rundock/wiki/Build-in-Operations) or [plugin operations](https://github.com/hiracy/rundock/wiki/Plugin-Operation.)

## &#x3008;operation_content&#x3009;

- Type:  Any
- Requied: false

Specify operation contents.(If you make plugin, its depend on implementation)

## hook

- Type:  Hash
- Requied: false

Specify the hooks to be executed after the operations.

## &#x3008;hook_name&#x3009;

- Type:  String or Array&#x3008;String&#x3009;
- Requied: true

Specify [hook aliases](https://github.com/hiracy/rundock/wiki/Hook-Section).
