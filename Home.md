# Overview

LapisLazuli provides extra functionality for your [cucumber](http://cukes.info/) test suites. The library is structured in the following way:

1. It provides extensions to the cucumber World object - the object that provides all the methods you can use in your step definitions. These extensions are implemented in `WorldModule` modules.
1. It provides an enhanced version of the [watir](http://watir.com/) browser. Extensions to the browser are implemented in `BrowserModule` modules.

# Usage

The `LapisLazuli` module itself includes all `WorldModule` functionality provided by the library. To use all the extensions at once, simply do the following:

```ruby
# features/support/env.rb
require 'lapis_lazuli'
World(LapisLazuli)
```

However, you don't need to drink from the firehose, and can instead pick and choose which extensions to use:

```ruby
# features/support/env.rb
require 'lapis_lazuli/world/annotate'
World(LapisLazuli::WorldModule::Annotate)
```

There's one caveat: the most useful `WorldModule` is the `Browser` module, which handles creating and destroying an enhanced watir browser instance for you. To do so, this module includes quite a few other `WorldModules`. In fact, it's not the only module that does so. In many cases, then, simply including all of LapisLazuli is going to be the easiest.

# Documentation Structure

Because of the structure of the library, the wiki documentation is structured by `WorldModule` and `BrowserModule`, too.