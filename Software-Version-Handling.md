# Software Version Handling

As part of the convenience functionality, LapisLazuli provides some assistance if you are interested in logging or otherwise re-using the versions of software tested in the test suite.

# Storing Versions

In the simplest instance, you can use LapisLazuli helper functionality to store some software version information. This is best done in the cucumber `AfterConfiguration` step - that way this functionality will be executed exactly once per test run.

```ruby
# features/support/env.rb
require 'lapis_lazuli'
require 'lapis_lazuli/cucumber'
require 'lapis_lazuli/versions'
 
World(LapisLazuli)
 
AfterConfiguration do |config|
  LapisLazuli.software_versions = { :backend => '1.2.3' }
end
```

Requiring `lapis_lazuli/versions` will provide the `LapisLazuli.software_versions` variable. Its value is expected to be a hash, with software components as keys, and their versions as values. You could e.g. assemble this hash by importing versions from gems you're testing.

In itself, storing versions is hardly useful. You can access the same value in all step definitions, of course. Then, you could use the [[annotation|WorldModule::Annotate]] module for storing this version information:

```ruby
require 'lapis_lazuli/versions'

Given(/I do foo/) do
  annotate LapisLazuli.software_versions
end
```

# Placeholder

In addition to using the software versions hash directly, the [[variable|WorldModule::Variable]] module knows the `versions` placeholder which will be replaced with a JSON serialized string of the hash.

# Fetching Remote Versions

When using Watir, you will usually be testing web applications on remote servers. LapisLazuli provides some helper functionality for retrieving version information from a remote server, too:

```ruby
# features/support/env.rb
require 'lapis_lazuli'
require 'lapis_lazuli/cucumber'
require 'lapis_lazuli/versions'
 
World(LapisLazuli)
 
AfterConfiguration do |config|
  LapisLazuli.fetch_versions "/version.json"
end
```

This fetches the _relative_ URL you provide, and parses the result:

1. If the response MIME type includes `json`, it is interpreted as JSON.
1. If the response MIME type includes `xml`, it is interpreted as XML.

Of course, the relative URL needs to be relative to some server's address. To make matters more flexible, there are two ways you can provide this server endpoint:

1. Either by specifying a second endpoint parameter to `fetch_versions`:
```ruby
AfterConfiguration do |config|
  LapisLazuli.fetch_versions "/version.json", "http://www.my-server.com"
end
```
1. Alternatively, the `VERSION_ENDPOINT` environment variable overrides this second parameter.

It is advisable to use the second parameter for the default endpoint, and override it's value with VERSION_ENDPOINT whenever you need to.

## Cucumber Profiles

Luckily, [cucumber has its own configuration](https://github.com/cucumber/cucumber/wiki/cucumber.yml), and parses it prior to executing the `AfterConfiguration` hook.

As part of cucumber profiles, you can specify environment variables. You could simplify your life by e.g. configuring cucumber like this:

```yaml
# config/cucumber.yml
default: VERSION_ENDPOINT=http://some-url
```

## Persistence

In some cases, it is desirable to store software versions persistently, for example for post-mortem analysis when a test case went wrong. LapisLazuli provides all the necessary components to build this very simply.

The first thing to do is to not use the default `AfterConfiguration` hook from cucumber, but rather [[LapisLazuli's own Start hook|WorldModule::Hooks]]. This hook gets executed at the start of a test suite - or rather, to be more precise, just before the first scenario in the test suite. The main difference is that it has access to a fully constructed cucumber World object, with all the convenience helpers LapisLazuli provides.

```ruby
World(LapisLazuli)
 
LapisLazuli.Start do
  LapisLazuli.fetch_versions "/version.json"
end
```

Next, you can use the built-in [[metadata storage|WorldModule::Config#metadata]] to store the software versions in the metadata storage file.

```ruby
LapisLazuli.Start do
  LapisLazuli.fetch_versions "/version.json"
  metadata.set("software_versions", LapisLazuli.software_versions)
end
```

If you're using [[spriteCloud Calliope|https://calliope.pro]] and want to display your software versions in its reports, there's a little more you have to do.

At the time of writing, _spriteCloud Calliope_ only reports the browser and platform, both of which are pre-filled in `metadata` when a browser is *created*. Unfortunately, most test suites will create the browser instance after `LapisLazuli.Start` gets executed. You could conveniently use `LapisLazuli.After` instead, but might end up fetching versions with every scenario that gets executed.

In this case, it's best to split the hook up into two separate pieces:

```ruby
LapisLazuli.Start do
  # Fetch software versions once, at the start of the test suite.
  LapisLazuli.fetch_versions "/version.json"
end

LapisLazuli.After do
  # Overwrite e.g. the "platform" component of the automatically
  # created metadata
  data = metadata.get("browser")
  data["platform"] = LapisLazuli.software_versions["my software"]
  metadata.set("browser", data)
end
```

And there you have it. You've overwritten a field in the LapisLazuli metadata file that gets reported by _spriteCloud Calliope_.