### Difference to original Watir::Browser
The LL Browser is an extension on the Watir Browser class. Any functions that LL Browser doesn't implement will be forwarded to Watir in the background.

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
### Closing the browser
Both ```close``` and ```quit``` work.
```ruby
ll.browser.close
```
### Navigation
```ruby
ll.browser.goto "http://www.spritecloud.com"
```

### Waiting
Watir has ``element.wait_until_present`` for waiting until a single element is present on a page. LL also has a wait function that helps waiting for a particular text or html.
```ruby
ll.browser.wait(:timeout => 5, :text => "Hello World")
ll.browser.wait(:timeout => 5, :text => /Hello World/i)
ll.browser.wait(:timeout => 10, :html => "<span>", :condition => :while)
```

### Finding Elements
There are 4 function to help you searching for elements on a page. Although Watir already includes finding elements it is extended to raise error messages and filtering for only present elements.

0. find: Find a single element
0. findAll: Find a set of elements
0. findAllPresent: Find a set of present elements
0. findRandomized: Find a set and return a randomized Enumerator

All find functions share the same search options, but ``find`` has a few of its own
- ```:present => false``` By default find will only return present elements
- ```:error => false``` By default find will raise errors if an element can't be found
- ```:pick``` Which element to choose from the set
  - ```:first``` Default behavior, pick the first element
  - ```:last``` The last one
  - ```:random``` Pick a random one
  - ```5``` Pick the 5th element on the page


```ruby
# Find any link. same as ll.browser.a
ll.browser.find(:a)                      
ll.browser.find({:like => :a})


# same as ll.browser.a(:href => /test/)
ll.browser.find(:a => {:href => /test/})

# Find a link or if we can't find one a span (failovers)
ll.browser.find([:a, :span])   
# More complicated version:
ll.browser.find([
  {:a => {:class => "loginButton"}}, 
  {:a => {:href => /login/}},
  {:button => {:name => "login"}}
])

# Find element where an attribute contains something. 
# Uses XPath instead of the slower regexes:
# ll.browser.a(:href => /account\/login/)
ll.browser.find(:like => {
    :element => :a, 
    :attribute => :href, 
    :include => "account/login"
})
# A shorthand
ll.browser.find(:like => [:a, :href, "account/login"])
# Finding a single class is also possible if you add spaces around it
ll.browser.find(:like => [:a, :class, " login "])
# And also support for XPath text
ll.browser.find(:like => {
    :element => :a, 
    :attribute => :text, 
    :include => "Login"
})

# Finding based on name, id or text
ll.browser.find("login")
```
### Screenshots
To get a screenshot with a unique scenario name 
```
ll.browser.take_screenshot
```
It uses the ```screenshot_dir``` configuration option.

### Error checking
To find error on a page you can use
```
ll.browser.has_errors?
ll.browser.get_html_errors
```
It uses the ```error_strings``` configuration option to search the HTML of the page