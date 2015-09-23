
# Scenario YAML Structure

Rundock uses [Structured YAML](http://www.yaml.org/spec/1.2/spec.html#id2760395) File.
That has following sections.

1. [Scenario Section](https://github.com/hiracy/rundock/wiki/Scenario-Section)
2. [Target Information Section](https://github.com/hiracy/rundock/wiki/Target-Information-Section)
3. [Task Section](https://github.com/hiracy/rundock/wiki/Task-Section)
4. [Hook Section](https://github.com/hiracy/rundock/wiki/Hook-Section)

## Omit Sections

You can be omitted sections below Target Information.

### full sections

```
:
[scenario section]
:
---
:
[target information section]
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

### [sample]

```
- target: anyhost-01
  task:
    - anytask
  hook:
    - mail_to_anyuser
---
anyhost-01:
  host: 192.168.1.11
  ssh_opts:
    port: 22
    user: anyuser
---
anytask:
  command:
    - "cp /tmp/aaa /var/tmp/aaa"
---
mail_to_anyuser:
  hook_type: mail
  smtp_server: mail.rundock.org
```

### hook and task sections omitted

```
:
[scenario section with real hostname]
:
---
:
[target information section]
:
```

### [sample]

```
- target: anyhost-01
  command:
    - "cp /tmp/aaa /var/tmp/aaa"
---
anyhost-01:
  host: 192.168.1.11
  ssh_opts:
    port: 22
    user: anyuser
```

### minimam sections

```
:
[scenario section with real hostname]
:
```

### [sample]

```
# use defautl ssh configuration(https://github.com/hiracy/rundock/blob/master/default_ssh.yml)
- target: 192.168.1.11
  command:
    - "cp /tmp/aaa /var/tmp/aaa"
```

# Hostgroup YAML Structure

Hostgroup file is an alias of configuration up to target information sections.

It's used to complement the rundock-ssh.

### [sample]

```
# target section
- target: 192.168.1.11 # use default ssh
- target: host-alias-01
---
# target information section
host-alias-01:
  host: 192.168.1.12
  ssh_opts:
    port: 2222
    user: anyuser
    keys: ["~/.ssh/id_rsa_anyuser"]
```

```
rundock ssh -g /path/to/your-dir/hostgroup.yml -c 'your-gread-command'
```

## Externalize scenario sections

You can externalize to file other than scenario section by using command option.

### Usage

- --targetgroup/-g

	Externalize to target information section

- --tasks/-t

	Externalize to task information section

- --hooks/-k

	Externalize to hook information section

#### [sample]

```
$ rundock do /path/to/your_scenario.yml -g /path/to/your_target.yml -t /path/to/your_task.yml -k /path/to/your_hook.yml
```

##### your_scenario.yml

```
- target: host-alias-01
  task:
    - anytask
  hook:
    - logging
```

##### your_target.yml

```
host-alias-01:
  host: 192.168.1.12
  ssh_opts:
    port: 2222
    user: anyuser
    keys: ["~/.ssh/id_rsa_anyuser"]
```

##### your_task.yml

```
anytask:
  - "uname -a"
  - "sudo sed -i -e 's/HOSTNAME=old-host-01/HOSTNAME=new-host-01/g' /etc/sysconfig/network"
```

##### your_hook.yml

```
logging:
  hook_type: file
  filepath: /var/log/rundock.log
```
