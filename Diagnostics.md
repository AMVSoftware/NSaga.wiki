# Diagnostics

To verify that all your sagas are configured correctly, you can run a diagnostic on your assemblies:


```c#
var validator = new NSagaConfigurationValidator(new[] { typeof(VerySimpleSaga).Assembly });

validator.AssertConfigurationIsValid(); // exceptions should be thrown in case of errors
```

to be continued...