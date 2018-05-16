You can execute task with platform enviroments

- your_scenario.yml

```
- target: your_access_server
  task:
     - execute_with_environments
---
your_access_server:
  target_type: host
  host: 192.168.10.12
  ssh_opts:
    port: 2222
    user: anyuser
---
execute_with_environments:
  command:
    - echo "Your name is $USER"    # "Your name is anyuser"
```