# How to create

- [Create gem package](http://guides.rubygems.org/name-your-gem/) named rundock-plugin-hook-(your-plugin-name).

```
bundle gem rundock-plugin-hook-myplugin
```

- Create class that extended [Rundock::Hook::Base](https://github.com/hiracy/rundock/blob/master/lib/rundock/hook/base.rb) to (gem_root)/lib/rundock/plugin/hook/myplugin.rb.

```myplugin.rb
require 'rundock/hook/base'

module Rundock
  module Hook
    class MyPlugin < Base
      def hook(operation_attributes, log_buffer)
        :
      end
    end
  end
end
```

- [build and upload](http://guides.rubygems.org/publishing/).

## Rundock Plugin Helper(Args and Instance Variables)

### Args

#### operation_attributes

"operation_attributes" is array that are performed on one of target.

- myplugin.rb

```myplugin.rb
require 'rundock/hook/base'

module Rundock
  module Hook
    class MyPlugin < Base
      def hook(operation_attributes, log_buffer)
        # echo executed target name(all operations are same nodename)
        puts "#{operation_attributes[0][:nodename]}]"
        # echo executed operation name
        puts "#{operation_attributes[:operation_name]}]"
      end
    end
  end
end
```

#### log_buffer

"log_buffer" is all of the log that executed in a single target.

- myplugin.rb

```myplugin.rb
require 'rundock/hook/base'

module Rundock
  module Hook
    class MyPlugin < Base
      def hook(operation_attributes, log_buffer)
        # echo all log for target
        log_buffer.each do |log|
          puts(log.formatted_message)
        end
      end
    end
  end
end
```

### Instance Variables

#### contents

"@contents" is hook attributes in scenario and hook file.

- hook.yml

```
hook_file:
  filepath: /var/log/rundock.log
```

- scenario.yml

```scenario.yml
- node: anyhost-01
    hook:
      - hook_file
```

- myplugin.rb

```myplugin.rb
require 'rundock/hook/base'

module Rundock
  module Hook
    class MyPlugin < Base
      def hook(operation_attributes, log_buffer)
        # output target logs
        file = ::File.open(@contents[:filepath], 'w')
        file.puts("[hookname:#{@name} node:#{operation_attributes[0][:nodename]}]")
        log_buffer.each do |log|
          file.puts(log.formatted_message)
        end
        file.close
      end
    end
  end
end
```

For more detail. You can see this implements.

- [file hook](https://github.com/hiracy/rundock/blob/master/lib/rundock/plugin/hook/file.rb)
- [rundock-plugin-hook-slack](https://github.com/hiracy/rundock-plugin-hook-slack)
