# BrowserModule::Error

The error module extends the Watir browser with a few error detection functions.

- `get_html_errors` returns errors detected in the HTML content of a web page. See the `error_strings` [[configuration option|WorldModule::Config]] for details.
- `get_js_errors` returns errors detected in the JavaScript execution of a web page. This functionality is available through the use of the [[Proxy|WorldModule::Proxy]], and will not work without it.
- `get_http_status` returns the HTTP status code of a page request. This functionality is available through the use of the [[Proxy|WorldModule::Proxy]], and will not work without it.
- Finally, `has_error?` returns true if any of the above functions return errors. For the HTTP status code, that means any non-2xx value.

# Example

```ruby
Given(/I do foo/) do
  if browser.has_error?
    error "Browser has errors: #{browser.get_http_status}"
  end
end
```