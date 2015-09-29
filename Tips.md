# Use SSH gateway

You can use SSH gateway by ["Net::SSH::Proxy::Command"](https://github.com/capistrano/capistrano/issues/725), not only using ssh_config.

### [sample]

```
- target: second_access_server
  command:
    - hostname
---
second_access_server:
  target_type: host
  host: 192.168.10.12
  ssh_opts:
    port: 2222
    user: anyuser
    proxy: "Net::SSH::Proxy::Command.new('ssh -p22222 -i ~/.ssh/id_rsa first_access_server nc %h %p')"
```