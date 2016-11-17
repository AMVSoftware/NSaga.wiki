# NSaga Quick Start

Install it via NuGet:

```
PM> Install-Package NSaga
```

## Basic Configuration

The most basic configuration will look like this:

```c#
using NSaga;

class Program
{
    static void Main(string[] args)
    {
        var builder = Wireup.UseInternalContainer();
        var mediator = builder.ResolveMediator();
        var repository = builder.ResolveRepository();
    }
}
```

This will use internal dependency injection container to configure default implementations of all the dependencies.
This uses in-memory persistence - once your application restarts, you will loose that data. 
So this is not recommended for production use.

## Sql Server Storage
To save your data in SQL Server follow this steps:

* Execute [`install.sql`](https://github.com/AMVSoftware/NSaga/blob/master/src/NSaga/SqlServer/Install.sql) in your database. 
This will create required structures for NSaga to operate. Tables are created in separate `NSaga` schema. 
The same SQL script is also provided with the NuGet package - it will be in `.\packages\NSaga\lib\install.sql`.
* Provide a connection string for configuration:

```c#
var builder = Wireup.UseInternalContainer()
                    .UseSqlServer()
                    .WithConnectionString(@"Data Source=.\SQLEXPRESS;integrated security=SSPI;Initial Catalog=NSaga;MultipleActiveResultSets=True");
```
or you can put your connection string in your `app.config` or `web.config` and reference the connection string by name:

```xml
  <connectionStrings>
    <add name="NSagaDatabase" connectionString="Data Source=.\SQLEXPRESS;integrated security=SSPI;Initial Catalog=NSaga;MultipleActiveResultSets=True" providerName="System.Data.SqlClient" />
  </connectionStrings>
```
and configuration will be: 

```c#
var builder = Wireup.UseInternalContainer()
                    .UseSqlServer()
                    .WithConnectionStringName("NSagaDatabase");
```                            

## Define Saga

To use sagas you need to define the classes. A class is defined as saga when it implements `ISaga<TData>` interface. 
Where `TData` is a generic parameter for payload class - this is your POCO class that defines the state of a saga.  

```c#
using System;
using System.Collections.Generic;
using NSaga;

public class ShoppingBasketData
{
    // properties that you want to preserve between saga messages
}

public class ShoppingBasketSaga : ISaga<ShoppingBasketData>
{
    public Guid CorrelationId { get; set; }
    public Dictionary<string, string> Headers { get; set; }
    public ShoppingBasketData SagaData { get; set; }
}
```

All the properties above in `ShoppingBasketSaga` are defined by `ISaga<>`. This is the sceleton of your saga:

* `CorrelationId` is the overall identified for a saga. Any incoming message will be matched to a saga by this identifier.
* `Headers` is a generic storage for metadata - do as you please with this. Will not touch on that here, but you can learn more here: [Pipeline Hooks](Pipeline-Hooks).
* `ShoppingBasketData SagaData` is your saga state. `ShoppingBasketData` class is defined by you - this data is preserved by the framework.

## Messages

Sagas are driven by messages. Messages can either start a saga or continue the execution. Messages that start sagas are defined by `IInitiatingSagaMessage`:

```c#
public class StartShopping : IInitiatingSagaMessage
{
    public Guid CorrelationId { get; set; }
    public Guid CustomerId { get; set; }
}
```
Here `Guid CorrelationId` is the only property that is defined by `IInitiatingSagaMessage`. Everything else is part of the message.

Now tell your saga about this message - add `InitiatedBy<StartShopping>` as interface to the saga class. Add some intiating logic as well.
Perhaps as a starting point you would like to store customer id into saga data for persistence:

```c#
public class ShoppingBasketData
{
    public Guid CustomerId { get; set; }
}

public class ShoppingBasketSaga : ISaga<ShoppingBasketData>,
                                  InitiatedBy<StartShopping>
{
    public Guid CorrelationId { get; set; }
    public Dictionary<string, string> Headers { get; set; }
    public ShoppingBasketData SagaData { get; set; }

    public OperationResult Initiate(StartShopping message)
    {
        SagaData.CustomerId = message.CustomerId;

        return new OperationResult(); // no errors to report
    }
}
```

to be continued....