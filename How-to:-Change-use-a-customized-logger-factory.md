# Issue
Some times may be necessary to keep this logger façade but change the its implementation to add a new not-supported provider, disable the runtime discoverer, force another discoverer order or to simply avoid migrate all project classes.

# Resolution
1. Create a class that implements `org.bytemechanics.logger.internal.factory.LoggerFactoryAdapter`
1. Implement the mandatory method: 
```Java
public LoggerAdapter getLogger(final String _logger);
```
1. Add a System.properties during application initialization with the key `fluent.logger.adapter.factory` and value the previously created LoggerFactoryAdapter implementation canonical name.
1. After setting the property the next logger instantiation will use this new factory
   > Take in account that does not change the previously created loggers, therefore its important to set this value in the very beginning of the application start-up