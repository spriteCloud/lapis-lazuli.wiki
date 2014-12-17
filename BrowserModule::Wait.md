# BrowserModule::Wait

TODO

### Waiting
Watir has ``element.wait_until_present`` for waiting until a single element is present on a page. LL also has a wait function that helps waiting for a particular text or html.
```ruby
ll.browser.wait(:timeout => 5, :text => "Hello World")
ll.browser.wait(:timeout => 5, :text => /Hello World/i)
ll.browser.wait(:timeout => 10, :html => "<span>", :condition => :while)
```
