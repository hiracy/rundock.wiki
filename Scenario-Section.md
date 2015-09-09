
# Scenario Section

The scenario section, you can write the flow of the target and its processing.

# structure

```
- target: <target_name>
  <operation_name>:
    - <operation_detail>
    - :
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

## target:

- Type:  Array(Hash{String:String})
- Requied: true
- Parrent: none(Root)

Specify in order from the top of the unit of processing.


#### target_name

- Type:  String

Specify [target](https://github.com/hiracy/rundock/wiki/Scenario-TargetInfo) or **resolvable hostname or real ip address**.




