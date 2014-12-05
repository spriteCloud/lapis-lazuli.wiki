Lapis Lazuli library consist of a module called LapisLazuli and its main class LapisLazuli.
The class is a singleton, which means that any reference to LL will be the same instance with links to the same browser window.

## Generating a Cucumber project
The library contains a default Cucumber template with some examples.
```
$ lapis_lazuli create <projectpath>
```
## Adding it to existing Cucumber project
The following needs to be at the top of ```features/support/env.rb``` to enable the library
```ruby
require 'lapis_lazuli'
require 'lapis_lazuli/cucumber'

ll = LapisLazuli::LapisLazuli.instance
ll.init("config/config.yml");
```
