# What's Rundock Plugin?

Rundock is plugin-based framework.

You can get a variety of operation by making two following plugin.

1. [Operation Plugin](https://github.com/hiracy/rundock/wiki/Plugin-Operation)
2. [Hook Plugin](https://github.com/hiracy/rundock/wiki/Plugin-Hook)

## Operation Plugin

Operation Plugin can run your code on the targets specified in the scenario file.

Rundock provides the node information and the execution interface for plugins.

## Hook Plugin

Hook Plugin can run your code after node execution.

Rundock provides the node information and log information for plugins.

## How to create plugins

Rundock Plugin is another gem package.

If you make gem package and deploy GEM_PATH that was included Rundock::Operation::Base or Rundock::Hook::Base subclasses, Rundock load that class automatically.
