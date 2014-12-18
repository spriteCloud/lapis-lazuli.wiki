# Contributing

Contributions to LapisLazuli are welcome!

Of course, the usual [fork & pull request](https://help.github.com/articles/using-pull-requests/) approach is appreciated. However, there are less intrusive ways for developing additional code and submitting them for inclusion.

1. Fork it
1. Create your feature branch (`git checkout -b my-new-feature`)
1. Commit your changes (`git commit -am 'Add some feature'`)
1. Push to the branch (`git push origin my-new-feature`)
1. Create new Pull Request

When you are contributing, it will make sense not to use a released version of
Lapis Lazuli, but either a github branch or your local changes instead.

## Use Github version of Lapiz Lazuli

The `create` command knows a `--branch` parameter for specifying a github branch.
If specified, the newly created or updated project will require this github
branch instead of a release version of Lapis Lazuli.

## Use local version of Lapis Lazuli

You can force bundler to use your locally checked out Lapis Lazuli instead of
a github or release version by running:

    $ bundle config local.lapis_lazuli /path/to/local/lapis_lazuli
    $ bundle install

That will resolve the `lapis_lazuli` dependency to the local version.

## Contributing Modules

1. Keep your functionality well-structured in modules
1. Include the modules in the cucumber World object or the browser for development and testing
1. Submit them as an attachment in an issue; we'll take care of reviewing & merging the code.

## WorldModule

In many instances, the best thing to do is to collect your code in a new WorldModule. If it's reasonably self-contained, chances are that it can be included in LapisLazuli with little effort and pain.

```ruby
# features/support/env.rb
require 'lapis_lazuli'
require 'lapis_lazuli/cucumber'

module Foo
  def bar
  end
end

World(LapisLazuli, Foo)
```

This isn't particularly specific to LapisLazuli yet, and you could bundle your `Foo` module in your own project. But you might want to make use of LapisLazuli functionality in there:

```ruby
# features/support/env.rb
require 'lapis_lazuli'
require 'lapis_lazuli/cucumber'

module Foo
  include LapisLazuli::WorldModule::Config
  def bar
    x = env_or_config("my_variable")
    # do something with x
  end
end

World(LapisLazuli, Foo)
```

And

```ruby
# features/step_definitions/steps.rb
Given(/I do foo/) do
  bar # now exists
end
```

## BrowserModule

Developing browser modules follows much the same pattern. You write your code in a module, and then instead of registering it with the World object, you inform LapisLazuli that you want to include it as a BrowserModule.

```ruby
# features/support/env.rb
require 'lapis_lazuli'     
require 'lapis_lazuli/cucumber'

module Foo
  include LapisLazuli::BrowserModule::Find
  def bar
    x = find(:id => 'bar')
    # do something with x
  end
end

World(LapisLazuli)
LapisLazuli::WorldModule::Browser.browser_module(Foo)
```

And

```ruby
# features/step_definitions/steps.rb
Given(/I do foo/) do
  browser.bar # now exists
end
```

*Note:* The `browser_module` functionality is not yet included in version 0.5.0 of LapisLazuli, but a later addition.