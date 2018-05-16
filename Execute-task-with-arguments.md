You can execute task with any string arguments

- your_scenario.yml

```
- target: deploy_to_servers
  task:
     - execute_with_arguments aaa bbb
     - execute_with_arguments_all aaa bbb ccc
---
deploy_to_servers:
  target_type: group
  targets:
    - 192.168.10.11
    - 192.168.10.12
---
execute_with_arguments:
  command:
    - echo $1 $2    # "aaa bbb"
execute_with_arguments_all:
  command:
    - echo $@       # "aaa bbb ccc"
```