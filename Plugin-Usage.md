# Show Rundock Plugins

```
gem search "rundock-plugin-*"
```

# Install

```
gem install "rundock-plugin-(your-wanted-plugin)"
```

# Upload your Rundock Plugin

1. [Create your gem package](http://guides.rubygems.org/make-your-own-gem/) that name should rundock-plugin-operation-(yourplugin) or rundock-plugin-hook-[your-plugin].(**Rundock load based on gem package name**)
2. Make your code that extended Rundock::Operation::Base or Rundock::Hook::Base.
3. Write your code. 
4. [Upload your gem](http://guides.rubygems.org/publishing/) to rubygems.org.