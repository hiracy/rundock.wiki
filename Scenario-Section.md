
# Scenario Section

Scenario section, you can write flow of target array and its processing.

# structure

### [scheme(Kwalify)]

```
type: seq
sequence:
  - type: map
    mapping:
    'target':
      type:     str
      required: false
      mapping:
      <operation_name>:
        type:     map
        required: true
    'target_group':
      type:     str
      required: false
      mapping:
      <operation_name>:
        type:     map
        required: true
    <other_target_name>:
      type:     str
      required: false
      mapping:
      <operation_name>:
        type:     map
        required: true
    'hook':
      type:
        - str
        - seq
      required: false
```

### [sample]

```
- target: 192.168.10.11
  command:
    - hostname
    - cp /tmp/aaa /var/tmp/aaa
- target: 192.168.10.12
  command:
    - hostname
    - cp /tmp/bbb /var/tmp/bbb
- target_group: anyhostgroup
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
---
anyhostgroup:
  target_type: group
  targets:
    - anyhost-01
    - anyhost-02
anyhost-01:
  target_type: host
  host: 10.1.10.11
anyhost-02:
  target_type: host
  host: 10.1.10.12
  ssh_opts:
    port: 2222
    user: anyuser
```

# detail

## target

Specify target in order from top of unit of processing.

- Requied false

|Value    |Content|
|:--------|:------|
|String   |Specify [target](https://github.com/hiracy/rundock/wiki/Target-Information-Section) or **resolvable hostname or real ip address**|

## target_group

Specify targets that defined target information section in order from top of unit of processing.

- Requied false

|Value    |Content|
|:--------|:------|
|String   |Specify [target group](https://github.com/hiracy/rundock/wiki/Target-Information-Section)|

## &#x3008;operation_name&#x3009;

Specify [built-in operations](https://github.com/hiracy/rundock/wiki/Build-in-Operations) or [plugin operations](https://github.com/hiracy/rundock/wiki/Plugin-Operation).

- Requied false

|Value    |Content|
|:--------|:------|
|Any      |Specify operation contents.(If you make plugin, its depend on implementation)|

## hook

Specify hooks to be executed after operations.

- Requied false

|Value    |Content|
|:--------|:------|
|String   |Specify individual [hook aliase](https://github.com/hiracy/rundock/wiki/Hook-Section) or 'all'|
|Array    |Specify individual [hook aliases](https://github.com/hiracy/rundock/wiki/Hook-Section)        |