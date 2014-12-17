# WorldModule::Browser

The module makes available a watir based browser instance, and handled automatic closing of the browser as necessary and configured.

The module exposes two new functions:

- `has_browser?` returns true if a browser instance is up and running.
- `browser` is the browser instance in question.

# Usage

```ruby
Given(/I do foo/) do
  browser.goto "http://some-url"
end
```

# Configuration

The module also includes on the WorldModule::Config module, which means you can configure what precisely it should do.

First of all, the `BROWSER` environment variable or the `browser` configuration option determines which browser is being created. Available browsers depend a little on the operating system you're running on, but include:

- `firefox` - **default**
- `chrome`
- `safari`
- `ie` - only on Windows
- `ios` - only on OS X

Second, the `CLOSE_BROWSER_AFTER` environment variable or the `close_browser_after` configuration option determine when LapisLazuli closes the browser. Available options include:

- `feature` - **default** close the browser after every feature
- `scenario` - close the browser after every scenario
- `end` - close the browser at the end of the test run
- `never` - never close the browser

# Further Reading

The browser instance that is returned is an enhanced version of the watir browser. Read documentation on `BrowserModules` for details on what it can do.

The browser instances created also automatically uses the proxy set up in the [[Proxy|WorldModule::Proxy]] module.