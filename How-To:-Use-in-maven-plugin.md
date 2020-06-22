# Issue
Maven plugins has its own logging system, FluentLogger allows seamlessly integration.

# Resolution
1. In your maven Mojo ```execute()``` method first of all you need to initialize the ```org.bytemechanics.logger.factory.LoggerFactoryMavenPluginImpl```:
   ```Java
	@Override
	public void execute() throws MojoExecutionException, MojoFailureException {

		try(LoggerFactoryMavenPluginImpl loggerFactory=new LoggerFactoryMavenPluginImpl(getLog())){
			final FluentLogger logger=FluentLogger.of("my-logger");
			(...)
		}catch(Exception e){
			throw new MojoFailureException("Can not generate test source wrappers", e);
		}
	}
   ```
1. When you want to use the logging instantiate your logger, but do not use static logs, instantiate in constructor or inside methods:
   ```Java
	class MyClass{
		
		final FluentLogger logger;
		
		public MyClass{
			this.logger=FluentLogger.of("my-logger");
		}
		
		(...)

		public void myMethod(){
			this.logger.info("myMethod has started");
			(...)
		}
	}
   ```
