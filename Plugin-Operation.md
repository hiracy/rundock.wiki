# How to create

- [Create gem package](http://guides.rubygems.org/name-your-gem/) named rundock-plugin-operation-(your-plugin-name).

```
bundle gem rundock-plugin-operation-myplugin
```

- Create class that extended [Rundock::Operation::Base:(https://github.com/hiracy/rundock/blob/master/lib/rundock/operation/base.rb) to (gem_root)/lib/rundock/plugin/operation/myplugin.rb.

```myplugin.rb
require 'rundock/operation/base'

module Rundock
  module Operation
    class MyPlugin < Base
      def run(backend, attributes)
        :
      end
    end
  end
end
```

- [build and upload](http://guides.rubygems.org/publishing/).

## Rundock Plugin Helper(Args)

### Args

#### backend

"backend" is [Rundock::Backend](https://github.com/hiracy/rundock/blob/master/lib/rundock/backend.rb) instance. This provides execute on target.

- myplugin.rb

```myplugin.rb
require 'rundock/operation/base'

module Rundock
  module Operation
    class MyPlugin < Base
      def run(backend, attributes)
        # write 'aaa' on target
        backend.run_command("echo > 'aaa' > /tmp/aaa")
      end
    end
  end
end
```

#### attributes

"attribute" is scenario and target information. This provides the information at that time.

- scenario.yml

```scenario.yml
- node: anyhost-01
  myplugin:
    - 'bbb'
```

- myplugin.rb

```myplugin.rb
require 'rundock/operation/base'

module Rundock
  module Operation
    class MyPlugin < Base
      def run(backend, attributes)
        # write 'bbb' on target
        backend.run_command("#{attributes[:myplugin][0]}")
      end
    end
  end
end
```

For more detail. You can see this implements.

- [sample_operation](https://github.com/hiracy/rundock/blob/master/lib/rundock/plugin/operation/sample_operation.rb)
- [rundock-plugin-operation-itamae](https://github.com/hiracy/rundock-plugin-operation-itamae)
