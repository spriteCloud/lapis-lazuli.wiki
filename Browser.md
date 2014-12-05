### Creating a browser
LL will open a browser window according the the configuration file whenever you try to use ```ll.browser```. This window will be managed by LL and all features below are supported.

To create a second window or even a different browser you can easily create a new Watir::Browser instance with:
```ruby
second_browser = ll.browser.create :chrome
```
Both the LL browser window and the other browsers support arguments.
```ruby
ll.browser :firefox, :profile => 'default'
```
As the LL browser is only initiated once the arguments must be passed before using the browser. A suggestion is doing it in the ```env.rb``` directly below the ```ll.init``

### Restarting
Restarting the LL browser will close and open the browser with the same settings the original had.
```ruby
ll.browser.restart
```
### Navigation
```ruby
ll.browser.goto "http://www.spritecloud.com"
```
