# Diagnostics

To verify that all your sagas are configured correctly, you can run a diagnostic on your assemblies:


```c#
var validator = new NSagaConfigurationValidator(new[] { typeof(VerySimpleSaga).Assembly });

validator.AssertConfigurationIsValid(); // exceptions should be thrown in case of errors
```

Validator goes through all saga classeses in the provided assembly and checks for the following things:

* All sagas have an initiator message
* Messages are not shared between the sagas

It is recommended to have this validation executed as one of the unit tests for your CI server.