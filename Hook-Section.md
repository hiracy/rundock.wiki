
# Hook Section

Hook section, you can write entity of hooks specified in scenario section.

Hook action is fired after execution of each targets.

# structure

### [scheme(Kwalify)]

```
type: map
mapping:
  <hook_name>:
    type:     map
    required: false
    mapping:
      'hook_type':
        type:     str
        required: true
      <hook_content>:
        type:     any
        required: false
```

### [sample]

```
- target: anyhost-01
  command:
    - "rm -f /var/tmp/aaa"
  hook: file_hook_one
---
anyhost-01:
  host: 192.168.10.11
  ssh_opts:
    port: 22
    user: anyuser
---
---
logging:
  hook_type: file
  filepath: /var/log/rundock.log
```

### detail

#### &#x3008;hook_name&#x3009;

Specify hook entity of [scenario section](https://github.com/hiracy/rundock/wiki/Scenario-Section#operation_name).

- Requied false

|Value  |Content|
|:------|:------|
|Hash   |hook entity|

#### hook_type

Specify hook type(subclass of Rundock::Base snake case).

- Requied true

|Value  |Content|
|:------|:------|
|String |hook type|

#### &#x3008;hook_content&#x3009;

Specify [plugin hooks content](https://github.com/hiracy/rundock/wiki/Plugin-Hook).

- Requied false

|Value  |Content|
|:------|:------|
|Hash   |hook content|