# Installation

- Install ruby from [RubyInstaller](http://rubyinstaller.org/downloads/)
- Download [RubyGems](https://rubygems.org/pages/download) `zip` file and extract it into new folder inside Ruby folder
- `cd` into RubyGems folder and execute as Administrator `ruby setup.rb`
- Download [DevKit](http://rubyinstaller.org/downloads/) and extract it into new folder inside Ruby folder
- As Administrator execute `ruby dk.rb init` and `ruby dk.rb install`
- Get Bundler gem using `gem install bundler`

# Configuring environment

```
bundle install
bundle exec guard init nanoc
```

# Development process

```
# Start Guard to autocompile nanoc
bundle exec guard

# Start local server
nanoc view
```