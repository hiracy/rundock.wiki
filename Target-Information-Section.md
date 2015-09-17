
# Target Information Section

Target Information section, you can write entity of the target specified in the scenario section.

# structure

### [scheme(Kwalify)]

```
type: map
mapping:
  - type: map
    mapping:
    <target_name>:  map
      mapping:
        "target_type":
          type: str
          required: false
        "host":
          type:  str
          required: false
        "ssh_opts":
          type:  map
          required: false
        <target_depend_attributes>:
          type: any
          required: false
```

### [sample]

```
- target: anyhost-01
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
- target_group: anyhostgroup
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
---
anyhostgroup:
  target_type: group
  targets:
    - anyhost-01
    - anyhost-02
anyohost-01:
  host: 192.168.1.11
  ssh_opts:
    port: 22
    user: anyuser
  machine_type: ec2
anyohost-02:
  host: 192.168.1.12
  ssh_opts:
    port: 2222
    user: anotheruser
  machine_type: ec2
```

# detail

#### &#x3008;target_name&#x3009;

Specify the target entity of [scenario section](https://github.com/hiracy/rundock/wiki/Scenario-Section#operation_name).

- Requied false

|Value  |Content|
|:------|:------|
|Any    |target entity|

## &#x3008;target_type&#x3009;

Specify the target entity of scenario section or target_group.

- Requied false

|Value  |Content|
|:------|:------|
|Any    |target entity|

## target_type

Specify the target type of target.

- Requied false
- Default 'host'

|Value    |Content|
|:--------|:------|
|String   |host: target is host<br>group: target is group   |

## host

Specify the ssh accessible hostname or IP address.

- Requied true

|Value    |Content|
|:--------|:------|
|String   |ssh accessible hostname or IP address|

## ssh_opts

Specify the detail attributes of target.

- Requied false

|Value    |Content|
|:--------|:------|
|Hash     |Specify the [Net::SSH::Config](http://net-ssh.github.io/ssh/v2/api/classes/Net/SSH/Config.html)|

## &#x3008;target_depend_attributes&#x3009;

Specify the target depends attributes.

If you specified target_group, you must specify member targets in target section.

You can use this for [your plugins](https://github.com/hiracy/rundock/wiki/Plugin-Operation).

- Requied false

|Value    |Content|
|:--------|:------|
|Any     |Specify the host depends contents|
