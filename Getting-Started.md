## Concept

- Simple interface and configurations for orchestration various systems 
- Push type task pipeline
- Extensible and pluggable design

## Installation

```
$ gem install rundock
```

## Usage

### Configure your default ssh options

Firstly, you need to make config to log in with ssh

```
$ rundock configure
```

### Command execution with all in one scenario configuration

Edit your operation scenario to "[scenario.yml](https://github.com/hiracy/rundock/blob/master/scenario_sample.yml)" like this sample.

```
# scenario section
- target: 192.168.1.11                                                                          # ssh access ip address
  command:                                                                                      # command line to execute in order
    - "sudo hostname new-host-01"
    - "sudo sed -i -e 's/HOSTNAME=old-host-01/HOSTNAME=new-host-01/g' /etc/sysconfig/network"
- target: host-alias-01
  command:
    - "sudo yum -y install ruby"
  task:
    - update_gem
    - install_bundler
---
# target information section
host-alias-01:
  host: 192.168.1.12
  ssh_opts:
    port: 2222
    user: anyuser
    keys: ["~/.ssh/id_rsa_anyuser"]
---
# task information section
update_gem:
  command:
    - "sudo gem update --system"
    - "sudo gem update"
install_bundler:
  command:
    - "sudo gem install bundler --no-ri --no-rdoc"
```

and execute rundock.

    $ rundock do /path/to/your-dir/scenario.yml

### Live command execution with host configuration

Edit your targetgroup to "targetgroup.yml" like this sample.

```
# target section
- target: 192.168.1.11       # ssh access ip address
- target: host-alias-01      # target alias name
---
# target information section
host-alias-01:               # target alias detail
  host: 192.168.1.12         # ssh access ip address
  ssh_opts:                  # ssh access information
    port: 2222
    user: anyuser
    keys: ["~/.ssh/id_rsa_anyuser"]
```

and execute rundock.

    $ rundock ssh -g /path/to/your-dir/targetgroup.yml -c 'your-gread-command'

### Command execution with default ssh options

You can also specify [default_ssh_options.yml](https://github.com/hiracy/rundock/blob/master/default_ssh.yml) [(Net::SSH options)](http://net-ssh.github.io/net-ssh/classes/Net/SSH.html) file contents that you specified "-d" option to the default ssh options.

- use ad hoc ssh configuration

```
$ rundock ssh -g /path/to/your-dir/targetgroup.yml -c 'your-gread-command' -d /path/to/your-dir/default_ssh_options.yml
```

- use scenario file

```
$ rundock do /path/to/your-dir/scenario.yml -d /path/to/your-dir/default_ssh_options.yml
```

You can see from `rundock -h` command.

```
Commands:
  rundock do [SCENARIO] [options]  # Run rundock from scenario file
  rundock help [COMMAND]           # Describe available commands or one specific command
  rundock ssh [options]            # Run rundock ssh with various options
  rundock version                  # Print version

Options:
  -l, [--log-level=LOG_LEVEL]
                                             # Default: info
      [--color], [--no-color]
                                             # Default: true
      [--header], [--no-header]
                                             # Default: true
      [--short-header], [--no-short-header]
      [--date-header], [--no-date-header]
                                             # Default: true
```

## Documentations

- [Rundock Wiki](https://github.com/hiracy/rundock/wiki)