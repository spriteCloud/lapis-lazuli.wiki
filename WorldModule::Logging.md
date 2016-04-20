# WorldModule::Logging

The logging module primarily provides a `log` instance that is an almost regular [ruby Logger](http://www.ruby-doc.org/stdlib-1.9.3/libdoc/logger/rdoc/Logger.html). Instead of logging only to one destination, however, the output gets printed to `STDOUT` and added to a log file.

# Usage

```ruby
Given(/I do foo/) do
  log.info "this is an info message"
end
```

# Log Levels

The log instance recognizes all log levels that the ruby Logger does. In addition it also accepts string values corresponding the the Logger constants for convenience:

```ruby
log.level = Logger::WARN # same as below
log.level = "WARN"       # same as above
```

# Configuration

The module's configuration values are mostly concerned with the log file location. By default, the location of the log file is the `log_dir` configuration option, and the name is the same as the configuration file, except with the `.log` extension.

Alternatively you can provide the `log_file` configuration option to override the location and name entirely.

You can also specify a `log_level` configuration option instead of specifying it in code as shown above.

# Combining with cucumber

To show all your `log.debug` information during a local run use `-x`:
```
cucumber -t @my_tag -x
```
Best practice is to use the LL `log.debug` when outputting any extra information, instead of doing a `puts`.