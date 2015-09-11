# Build in Operations

Rundock operations basically consists of a plug-in module.

However, the following you can use by default.

## command

Execute commands.

[scheme(Kwalify)]

```
type: seq
sequence:
  - type: str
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

## task

Execute Tasks in accordance with [Task Informations](https://github.com/hiracy/rundock/wiki/Task-Section).

[scheme(Kwalify)]

```
type: seq
sequence:
  - type: str
```

[sample]

```
- target: 192.168.10.11
  task:
    - any_task
---
---
any_task:
  command:
    - sed -i -e "s/abc/def/g" /var/tmp/aaa
```

## deploy

Copy local file or directories to remote nodes.

[scheme(Kwalify)]

```
type: seq
sequence:
  - type: map
    mapping:
      'src':
        type: str
      'dst':
        type: str
```

[sample]

```
- target: 192.168.10.11
    task:
      - deploy_task
- target: 192.168.10.12
    task:
      - deploy_task
- target: 192.168.10.13
    task:
      - deploy_task
---
---
deploy_task:
  deploy:
    - src: /var/rundock/srcfiles/srcfile
      dst: /etc/rundock/dst.conf
    - src: /var/rundock/srcdirs/srcdir
      dst: /etc/rundock/dst
```