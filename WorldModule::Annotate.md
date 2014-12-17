# `WorldModule::Annotate`

Annotations are an enhanced version of [cucumber's embed functionality](http://cukes.info/reports.html) - they allow you to annotate your current step with extra information:

```ruby
Given(/I do foo/) do
  annotate "foo"
  annotate :foo => 'bar', :something => 'else'
end
```

If you use a report formatter that honours cucumber's embed functionality (e.g. `--format json_pretty`), then these annotations will be part of the step reporting data, in JSON format.