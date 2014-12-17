# Overview
The LL Browser is an extension on the Watir Browser class. Any functions that LL Browser doesn't implement will be forwarded to Watir in the background.

# Creating a browser
LL will open a browser window according the the configuration file whenever you try to use ```browser```. This window will be managed by LL and all features below are supported.

To create a second window or even a different browser you can easily create a new Watir::Browser instance with:
```ruby
second_browser = browser.create :chrome
```
Both the LL browser window and the other browsers support arguments.
```ruby
browser :firefox, :profile => 'default'
```
As the LL browser is only initialized once, the arguments must be passed before using the browser. A suggestion is doing it in the ```env.rb``` directly after adding to the World object.

# Restarting
Restarting the LL browser will close and open the browser with the same settings the original had.
```ruby
browser.restart
```
# Closing the browser
Both ```close``` and ```quit``` work.
```ruby
browser.close
```
# Navigation
```ruby
browser.goto "http://www.spritecloud.com"
```

# Further Reading

All other functionality of the Browser class is either inherited from [the Watir browser](http://www.rubydoc.info/gems/watir-webdriver/Watir/Browser), or documented in one of the `BrowserModule` sections.