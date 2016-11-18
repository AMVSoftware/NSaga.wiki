# What is Saga and why use it? Concepts Explained

You are probably stil puzzling about the whole Saga thing. There are a few articles available (see rerferences) but I'll try to summarise here. 
If you short on time I highly recommend [reading part of SOA Patterns book](http://www.rgoarchitects.com/Files/SOAPatterns/Saga.pdf) about sagas - mostly you need first 4 pages. 

## Saga

Saga is a long-running transaction. Or you can call it Unit of Work. Or you can call it multi-step operation. 
I'm more in favour of the last one and that's how I've been building this framework.

NSaga allows you to complete multi-step operation or activity. This slightly differs from the classic "long-running transaction", 
but I'm still not sure what that means *exactly*. So for the purpose of this framework I propose this definition:

> Saga is a multi-step operation or activity that has persisted state and is operated by messages. 
Saga defines behavious and state, but keeps them distinctly separated.

## Other Saga Frameworks

There are a few other impelmentations of Sagas. All of them require you to use a message bus: 
* [NServiceBus](https://docs.particular.net/nservicebus/sagas/) 
* [Rhino Service Bus](https://ayende.com/blog/3811/rhino-service-bus-saga-and-state)
* [Mass Transit](http://docs.masstransit-project.com/en/v2-master/overview/saga.html)

For my original purposes adding a service bus to my project was an overkill. Instead I'm using in-process mediator. This does not let you have multiple disconnected services send messages through to a saga - (for that use one of the bus implementations above). 

A lot of ideas have been _stolen_ from the frameworks above. API is very similar to NServiceBus and some ideas in code have been borrowed from Rhino Service Bus. For that I'm thankful to these projects.


## NSaga specifics

to be continued

# References

1. [SAGAS by Hector Garcaa-Molrna, Kenneth Salem](http://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
2. [SOA Patterns, ch.5.4 Sagas, Arnon Rotem-Gal-Oz](http://www.rgoarchitects.com/Files/SOAPatterns/Saga.pdf)
3. [Clarifying the Saga pattern](http://kellabyte.com/2012/05/30/clarifying-the-saga-pattern/)