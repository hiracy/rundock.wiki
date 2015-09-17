
# Task Information Section

Task Information section, you can write entity of the task operations specified in the scenario section.

# structure

### [scheme(Kwalify)]

```
type: map
mapping:
  <task_name>:
    type:     map
    required: false
    mapping:
      <operation_name>:
      type:     any
      required: false
```

### [sample]

```
- target: anyhost-01
  task:
    - write_echo
---
anyhost-01:
  target_type: host
  host: 192.168.10.11
---
write_echo:
  command:
    - echo 'Hello Rundock.' > /tmp/aaa
    - chmod 755 /tmp/aaa
    - sed -i -e "s/abc/def/g" /tmp/aaa > /etc/rundock/bbb 
```

### detail

#### &#x3008;task_name&#x3009;

Specify the task entity of [scenario section](https://github.com/hiracy/rundock/wiki/Scenario-Section#operation_name).

- Requied false

|Value  |Content|
|:------|:------|
|Any    |task entity|

#### &#x3008;operation_name&#x3009;

This content is same as [scenario section](https://github.com/hiracy/rundock/wiki/Scenario-Section#operation_name).