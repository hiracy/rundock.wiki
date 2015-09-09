
# Scenario Section

The scenario section, you can write the flow of the target and its processing.

# structure

```
- target: <target_name>
  <operation_name>:
    <operation_content>
  <operation_name>:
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
- Parrent: none(Root)

Specify in order from the top of the unit of processing.

### &#x3008;target_name&#x3009;

- Type:  String

Specify [target](https://github.com/hiracy/rundock/wiki/Scenario-TargetInfo) or **resolvable hostname or real ip address**.

## &#x3008;operation_name&#x3009;

- Type:  Array&#x3008;Hash&#x3009;
- Requied: false
- Parrent: none(Root)

Specify implemented operations or [plugin operations](https://github.com/hiracy/rundock/wiki/Plugin-Operation.)

## &#x3008;operation_content&#x3009;

- Type:  Any

Specify operation contents.(If you make plugin, its depend on implementation)
