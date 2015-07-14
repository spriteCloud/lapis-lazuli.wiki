# WorldModule::Config

The config module adds easy configuration to your test suite, including support for multiple test environments.

Primarily, it adds support for functions either checking for or returning configuration options either defined globally, or for a chosen test environment:

- `has_config?` returns true if the given configuration name is found.
- `config` returns the value of the given configuration name
- `has_env?` same as `has_config?`, but checks in the currently active test environment section of the configuration file.
- `env` same as `config`, but checks in the currently active test environment section of the configuration file.
- `has_env_or_config?` first checks in the currently active test environment section, then in the global section of the configuration file.
- `env_or_config` same as `config`, but performs the search as in `has_env_or_config?`.
- `metadata` contains test suite metadata, see below.

# Configuration File Location

Before including the module in cucumber's world, you may specify which configuration file base name to load. If you do not specify any, the default is `config/config.yml` - relative to the base directory of your test suite (i.e. where you would normally run `cucumber`).

```ruby
include 'lapis_lazuli'
LapisLazuli::WorldModule::Config.config_file = 'config/other.json'
World(LapisLazuli) # or World(LapisLazuli::WorldModule::Config)
```

As you can see by the example and the documentation so far:

1. You can specify any relative configuration file.
1. Input formats for the configuration file are [YAML](http://www.yaml.org/) and [JSON](http://www.json.org/).

Additionally, you can override the entire configuration file locally. To do so, you need to create a file with the same path, name prefix and extension to the configuration file you specified before loading the config module (e.g. `foo/bar.yml`), but you add one of the following suffixes to the file name:

- `foo/bar-debug.yml`
- `foo/bar-test.yml`
- `foo/bar-local.yml`

If the config module finds any of these local overrides, the override file will be used, and the main configuration file will be ignored entirely.

You can also use this mechanism for creating test environment specific files, e.g. `foo/bar-production.yml` would be loaded if the test environment is `production` (see below for how the test environment is chosen).

# Basic Usage

The configuration file treats keys at the global scope as either globally available configuration variables, or as test environments. In the latter case, it expects the values to have an object structure again:

```yaml
default_env: production       # global configuration variable, sets the default environment
close_browser_after: feature  # global configuration variable

staging:                      # 'staging' test environment
  close_browser_after: never  # overrides global, if this environment is selected

production:                   # 'production' test environment
  close_browser_after: end    # overrides global, if this environment is selected.
```

Which environment is chosen follows this logic:

1. If no environment is specified, only global configuration values are used.
1. If an environment is specified via the `default_env` configuration option, those environment's overrides are used.
1. If the environment variable `TEST_ENV` is set, the environment from that variable is used.

```bash
$ TEST_ENV=staging bundle exec cucumber # never closes the browser, given the above configuration
```

To make best use of this functionality, you should typically only use the `has_env_or_config?` and `env_or_config` functions to access configuration values in your test code.

# Reserved Configuration Options

You are free to use most configuration option names, but a few are interpreted by LapisLazuli. You can see which these are at any time by running the following:

```bash
$ lapis_lazuli config
```

Note that you can override any of these reserved configuration options on the command line by specifying the same name in all upper case letters as an environment variable. For example, the `browser` option will be overridden by the `BROWSER` environment variable.

# Metadata

Test suites run in a certain environment, and often it is of interest to examine what environment that was after the fact. For this purpose, this module adds a `metadata` field to the World.

The field is a key/value store; it's API primarily consists of a `has?`, `get` and a `set` method. They work much like you might expect:

```ruby
irb> metadata.get('x')
=> nil
irb> metadata.has?('x')
=> false
irb> metadata.set('x', 42)
=> 42
irb> metadata.has?('x')
=> true
irb> metadata.get('x')
=> 42
```

In addition to this functionality, `metadata` has a `writeToFile(fname)` function that automatically gets called at the end of the testsuite. By default, the metadata is written to a file `./storage/metadata.json`, but it is possible to override this location with a `METADATA_FILE` environment variable.

Note that `metadata` gets automatically populated with a value `"browser"`, whenever a browser instance is created:

```ruby
irb> browser.goto "some url" # Creates browser instance if none exists yet
irb> metadata.get("browser")
=> {
  "name" => "browser name",
  "version" => "browser version",
  "platform" => "e.g. Linux",
}
```