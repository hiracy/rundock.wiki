You can run scenarios with external library task files.

- your_scenario.yml

```
- target: deploy_to_servers
  task:
     - setting_nginx
---
deploy_to_servers:
  target_type: group
  targets:
    - 192.168.10.11
    - 192.168.10.12
---
setting_nginx:
  task
    - install nginx
    - deploy etc/nginx nginx.conf 644 nginx:nginx
```

- your_external_task_install.yml

```
install:
  command:
    - sudo yum -y install $@
```

- your_external_task_deploy.yml

```
deploy:
  task:
    - deploy_tmp $1 $2
    - deploy_dst $1 $2
    - change_attribute $3 $4 /$1/$2
deploy_tmp:
  deploy:
    - src: scenarios/$1/$2
      dst: /tmp/$2
deploy_dst:
  command:
    - sudo cp /tmp/$2 /$1/$2
    - sudo rm -f /tmp/$2
```

```
$ rundock do /path/to/your_scenario.yml -t /path/to/your_external_task_install.yml,/path/to/your_external_task_deploy.yml
```