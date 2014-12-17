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

## Caveat

Unfortunately, the `AfterConfiguration` hook is run without an initialized World object in cucumber. That means we cannot use LapisLazuli's configuration support for making all of this a little easier.

## Cucumber Profiles

Luckily, [cucumber has its own configuration](https://github.com/cucumber/cucumber/wiki/cucumber.yml), and parses it prior to executing the `AfterConfiguration` hook.

As part of cucumber profiles, you can specify environment variables. You could simplify your life by e.g. configuring cucumber like this:

```yaml
# config/cucumber.yml
default: VERSION_ENDPOINT=http://some-url
```