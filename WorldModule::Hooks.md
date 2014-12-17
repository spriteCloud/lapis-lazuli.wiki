# WorldModule::Hooks

Provides hooks for running before and after scenarios are executed. You typically do not have to use this module directly.

The hooks provided here are automatically added to cucumber's execution, but do nothing unless you included other `WorldModules`.

Some of the functionality covered here is:

- Automatic [[screenshot|BrowserModule::Screenshots]] taking on scenario failures
- Pausing after each scenario, if requested.
- Closing the [[browser|WorldModule::Browser]] after a scenario or feature, if requested.