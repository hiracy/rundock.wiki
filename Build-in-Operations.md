# Build in Operations

Rundock operations basically consists of a plug-in module.

However,You can use following operations by default.

## command

Execute commands(String) and options(Hash).

- options

|name    |value type|Content   |
|:-------|:---------|:---------|
|errexit |boolean   |Switch interruption when execution error has occured.|
|cwd     |string    |Change directory location.|
|sudo    |boolean   |Whether add sudo to head or not.|

### [scheme(Kwalify)]

```
type: seq
sequence:
  - type: str
  - type: map
  mapping:
  'errexit':
    type:     bool
    required: false
```

### [sample]

```
- target: 192.168.10.11
  command:
    - hostname
    - errexit: true
    - rm -fr /path/to/riskydir
    - errexit: false
    - rm -f /path/to/safetyfile
- target: anyhost-01
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
```

## task

Execute Tasks in accordance with [Task Informations](https://github.com/hiracy/rundock/wiki/Task-Section).

### [scheme(Kwalify)]

```
type: seq
sequence:
  - type: str
```

### [sample]

```
- target: 192.168.10.11
  task:
    - any_task
    - any_task_with_args arg1 arg2
    - any_task_with_running_platform_environment
---
---
any_task:
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
any_task_with_args:
  command:
    - echo $1 > /var/tmp/$2
any_task_with_running_platform_environment:
  command:
    - echo "My language is ${LANG}" > /home/${USER}
```

## deploy

Deploy local file or directories to remote nodes.

### [scheme(Kwalify)]

```
type: seq
sequence:
  - type: map
    mapping:
      'src':
        type: str
        required: true
      'dst':
        type: str
        required: true
      'erb':
        type: bool
        required: false
      'binding':
        type: map
        mapping:
          "<bind_name>":
            type:  map
            required: false
            mapping:
              "type":
                type:  str
                required: false
              "value":
                type: str
                required: true
```

### [sample]

```
- target_group: deploy_to_servers
    task:
      - deploy_task
---
deploy_to_servers:
  target_type: group
  targets:
    - anyhost-01
    - anyhost-02
    - anyhost-03
anyhost-01:
  host: 192.168.10.1
anyhost-02:
  host: 192.168.10.2
anyhost-03:
  host: 192.168.10.3
---
deploy_task:
  deploy:
    - src: /var/rundock/srcfiles/srcfile
      dst: /etc/rundock/dst.conf
    - src: /var/rundock/srcdirs/srcdir
      dst: /etc/rundock/dst
    - src: /var/rundock/srcfiles/src.erb
      dst: /etc/rundock/dst.compiled
      erb: true
      binding:
        hostname:
          type: command
          value: 'hostname'
        linux_ver:
          type: command
          value: 'uname -r'
```

### detail

#### src

- Requied true

|Value    |Content|
|:--------|:------|
|String   |Specify local file or erb template file or directory|

#### dst

- Requied true

|Value    |Content|
|:--------|:------|
|String   |Specify remote destination path|

### binding

- Requied false

|Value  |Content|
|:------|:------|
|Hash   |Specify mapping for template conversion|

### &#x3008;bind_name&#x3009;

- Requied false

|Value  |Content|
|:------|:------|
|Hash   |Specify mapping for conversion|

#### type

- Requied true

|Value  |Content|
|:------|:------|
|String |command: variable is command result|


#### value

- Requied true

|Value  |Content|
|:------|:------|
|Hash   |Specify variable for mapping|