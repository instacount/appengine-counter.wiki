# Getting Started

Appengine-counter can be found in maven-central.  To use it in your project, include the following dependency information:

    <dependency>
    	<groupId>io.instacount.appengine.counter</groupId>
		<artifactId>appengine-counter</artifactId>
		<version>2.0.2-SNAPSHOT</version>
    </dependency>

Sharded counters can be accessed via an implementation of <a href="https://github.com/instacount/appengine-counter/blob/master/src/main/java/io/instacount/appengine/counter/service/ShardedCounterService.java">ShardedCounterService</a>.  Currently, the only implementation is <a href="https://github.com/instacount/appengine-counter/blob/master/src/main/java/io/instacount/appengine/counter/service/ShardedCounterServiceImpl.java">ShardedCounterServiceImpl<a/>, which, if Counter deletion is required, requires a TaskQueue (the "/default" queue is used by default).

## Queue Configuration
    <queue-entries>
      <queue>
        <name>deleteCounterShardQueue</name>
        <!-- add any further queue configuration here -->
      </queue>
    </queue-entries>

Don't forget to add a URL mapping for the default queue, or for the queue mapping you specify below!  By default, the ShardedCounterService uses the default queue URL.  See <a href="https://developers.google.com/appengine/docs/java/taskqueue/overview-push#URL_Endpoints">here</a> for how to configure your push queue URL endpoints.
This project includes a default implementation of a servlet that can handle counter deletion, but you must wire it into your web framework in order for it to function properly.  See [here for an example](https://github.com/instacount/appengine-counter/tree/master/src/main/java/io/instacount/appengine/counter/ext/DefaultDeletionTaskHandler.java).

<i><b>Note that this queue is not required to be defined if Counter deletion won't be utilized by your application.</b></i>.

## Objectify Entity Registration
Next, be sure to register the appengine-counter entities that are required by the ShardedCounterService, as follows:

    ObjectifyService.factory().register(CounterData.class);
    ObjectifyService.factory().register(CounterShardData.class);
    ObjectifyService.factory().register(CounterShardOperationData.class);

## Indexing Counter Data
Counter data may optionally be indexed by supplying an instance of CounterIndexes.  Any of the fields on a Counter may optionally be indexed or non-indexed via this mechanism.  If not specified on a particular counter, the default is to not index any fields of a counter.

In a future release, the CounterService interface will be enhanced to allow for retrieving a pagable list of Counters, as well as allowing for sorting and filtering.  This enhancement lays the groundwork for this.  See issue #19 for more details.

## Spring: Default Setup
To utilize the ShardedCounterService with Spring, using the following glue code to provide a default configuration:

	<bean id="shardedCounterService"
		class="ShardedCounterServiceImpl">
	</bean>

## Spring: Custom Configuration
If you want to control the configuration of the ShardedCounterService, you will need to configure an instance of <b>ShardedCounterServiceConfiguration.Builder</b> as follows:

	<bean id="shardedCounterServiceConfigurationBuilder"
		class="ShardedCounterServiceConfiguration.Builder">

		<!-- The number of shards to create when a new counter is created -->
		<property name="numInitialShards">
			<value>3</value>
		</property>

		<!-- The default Memcache expiration for counter objects in seconds. -->
		<property name="defaultCounterCountExpiration">
			<value>300</value>
		</property>

		<!-- The name of the Queue for counter-deletion.  If this property is omitted, the default appengine queue is used -->
		<property name="deleteCounterShardQueueName">
			<value>deleteCounterShardQueue</value>
		</property>

		<!-- The URL callback path that appengine will use to process delete-counter message.  If this property is ommitted, the default appengine queue is used -->
		<property name="relativeUrlPathForDeleteTaskQueue">
			<value>/_ah/queue/deleteCounterShardQueue</value>
		</property>
	</bean>

Next, use the builder defined above to populate a <b>ShardedCounterServiceConfiguration</b>:

	<bean id="shardedCounterServiceConfiguration"
		class="ShardedCounterServiceConfiguration">

		<constructor-arg>
			<ref bean="shardedCounterServiceConfigurationBuilder" />
		</constructor-arg>

	</bean>

Finally, use the configuration defined above to create a <b>ShardedCounterService</b> bean.  Notice that you will also need to provide spring-bean configurations for the MemcacheService:

	<bean id="memcacheService" 
		class="com.google.appengine.api.memcache.MemcacheServiceFactory"
		factory-method="getMemcacheService">
	</bean>

	<bean id="shardedCounterService"
		class="ShardedCounterService">

		<constructor-arg>
			<ref bean="memcacheService" />
		</constructor-arg>

		<constructor-arg>
			<ref bean="shardedCounterServiceConfiguration" />
		</constructor-arg>

	</bean>


## Guice: Configuration using Annotations
To utilize the a default configuration of the <b>ShardedCounterService</b> with Guice, add the following methods to one of your Guice modules:

	@Provides
	@RequestScoped
	public Ofy provideOfy(OfyFactory fact)
	{
		return fact.begin();
	}

	@Provides
	@RequestScoped
	public MemcacheService provideMemcacheService()
	{
		return MemcacheServiceFactory.getMemcacheService();
	}

	// The entire app can have a single ShardedCounterServiceConfiguration, though making
	// this request-scoped would allow the config to vary per-request
	@Provides
	@Singleton
	public ShardedCounterServiceConfiguration provideShardedCounterServiceCoonfiguration()
	{
		return new ShardedCounterServiceConfiguration.Builder().withNumInitialShards(2).build();
	}

	// Be safe and make this RequestScoped though not technically needed to be RequestScoped 
	// since ShardedCounterServiceConfiguration and MemcacheService are immutable or utilize 
	// thread-local internally.
	@Provides
	@RequestScoped
	public ShardedCounterService provideShardedCounterService(MemcacheService memcacheService, ShardedCounterServiceConfiguration config)
	{
		return new ShardedCounterService(memcacheService, config);
	}

Don't forget to wire Objectify into Guice:

	public class OfyFactory extends ObjectifyFactory
	{
		/** Register our entity types */
		public OfyFactory()
		{
			final long registrationStartTime = System.currentTimeMillis();
			
			// ///////////////////
			// Register Entities
			// ///////////////////

			// ShardedCounter Entities
			register(Counter.class);
			register(CounterShard.class);

			OfyFactory.logger.info("Objectify Class Registration took "
				+ (System.currentTimeMillis() - registrationStartTime) + " millis");
		}

		@Override
		public Ofy begin()
		{
			return new Ofy(this);
		}
	}

For a more complete example of wiring Guice and Objectify, see the <a href="https://github.com/stickfigure/motomapia">Motomapia Source</a>. 

## Guice: Programmatic Configuring without Annotations
To utilize the default configuration of <b>ShardedCounterService</b> with Guice (without using Guice Annotations), add the following classes to your project to create Providers for the ShardedCounterServiceConfiguration, MemcacheService, and ShardedCounterService:

	public class MemcacheServiceProvider implements Provider<MemcacheService>
	{
		@Override
		public MemcacheService get()
		{
			return MemcacheServiceFactory.getMemcacheService();
		}
	}

	public class ShardedCounterServiceConfigurationProvider implements
			Provider<ShardedCounterServiceConfiguration>
	{
		@Override
		public ShardedCounterServiceConfiguration get()
		{
			return new ShardedCounterServiceConfiguration.Builder().withNumInitialShards(3).build();
		}
	}

	public class ShardedCounterServiceProvider implements Provider<ShardedCounterService>
	{
		private final ShardedCounterServiceConfiguration config;
		private final MemcacheService memcacheService;

		/**
		 * Required-args Constructor.
		 * 
		 * @param config
		 * @param memcacheService
		 */
		@Inject
		public ShardedCounterServiceProvider(final ShardedCounterServiceConfiguration config,
				final MemcacheService memcacheService)
		{
			this.config = config;
			this.memcacheService = memcacheService;
		}

		@Override
		public ShardedCounterService get()
		{
			return new ShardedCounterService(memcacheService, config);
		}
	}

Finally, wire everything together in the configure() method of one of your Guice modules:

	bind(MemcacheService.class).toProvider(MemcacheServiceProvider.class).in(RequestScoped.class);
	// The entire app can have a single ShardedCounterServiceConfiguration, though making
	// this request-scoped would allow the config to vary per-request
	bind(ShardedCounterServiceConfiguration.class).toProvider(ShardedCounterServiceConfigurationProvider.class);
	bind(ShardedCounterService.class).toProvider(ShardedCounterServiceProvider.class).in(RequestScoped.class);

