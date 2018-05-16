You can run scenarios with external library task files.

- your_scenario.yml

```
- target: deploy_to_servers
  task:
     - install_nginx
     - setting_nginx
     - start_nginx
---
deploy_to_servers:
  target_type: group
  targets:
    - 192.168.10.11
    - 192.168.10.12
---
install_nginx:
  task
    - install nginx
```

- your_external_task.yml

```
install:
  command:
    - sudo yum -y install $@
```

```
$ rundock do /path/to/your_scenario.yml -t /path/to/your_external_task.yml
```