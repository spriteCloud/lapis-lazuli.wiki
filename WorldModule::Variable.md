# WorldModule::Variable

The module manages a few useful variables to use in your test suite or error reporting. More importantly, however, it provides convenience functions for replacing placeholders in a string with the values of those variables.

# Managed Variables

- `scenario` is a scenario scope object that in turn holds other variables, containing (amongst others):
 - `time`, a hash with time related fields.
 - `uuid`, a per-scenario UUID.
 - `storage`, a per-scenario storage object. 
- `time` is a test run scope hash with time related fields.
- `uuid` is a test run scope UUID.
- `storage` an object for storing and retrieving values across a test run.

# Placeholders

You can always see the placeholders replaced by LapisLazuli by running the following command:

```bash
$ lapis_lazuli placeholders
```

The documentation provided there will give you more and more up-to-date information on this module's functionality than a Wiki can keep up with.

# Storage Objects

Storage objects expose the following main functionality:

- `set` allows you to set a key/value.
- `get` retrieves the value for a given key
- `has?` checks if a value exists for the given key
- `writeToFile` serializes the storage to a file, in JSON format.

Finally, when a test run ends, the storage contents are written to the directory configured by the `storage_dir` option, with the test run timestamp as the file name.