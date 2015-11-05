cailin186@gmail.com ▼ | My favorites ▼ | Profile | Sign out
 Logo	
simple-spring-memcached
A drop-in library to enable memcached caching in Spring beans via annotations
  
Project HomeWiki Export to GitHub
READ-ONLY: This project has been archived. For more information see this post.
Search   for    
 Getting_Started  
Useful information about current version 3.6.0 
Featured Updated Jun 15, 2015 by ragno...@gmail.com
Introduction
Dependencies
Configuration
Usage
@CacheKeyMethod
The Big 9 Annotations
@ReadThroughSingleCache , @ReadThroughMultiCache , @ReadThroughAssignCache
@InvalidateSingleCache , @InvalidateMultiCache , @InvalidateAssignCache
@UpdateSingleCache , @UpdateMultiCache , @UpdateAssignCache
Counter Annotations
@ReadCounterFromCache
@IncrementCounterInCache , @DecrementCounterInCache
@UpdateCounterInCache
Examples
@ReadThroughSingleCache
@InvalidateMultiCache
@UpdateAssignCache
Looking for more examples?
Spring 3.1 Cache Integration
Dependency
Settings
Features
Custom expiration time
Alternative cache storage
Infinispan
Couchbase
Amazon (AWS)
Additional Information
Exceptions
Serialization
Order of cache advice
Contact Us
Introduction
Distributed caching can be a big, hairy, intricate, and complex proposition when using it extensively.

Simple-Spring-Memcached (SSM) attempts to simplify implementation for several basic use cases.

This project enables caching in Spring-managed beans, by using Java 5 Annotations and Spring/AspectJ AOP on top of the spymemcached, xmemcached or Amazon ElastiCache Cluster Client for Java. Using Simple-Spring-Memcached requires only a little bit of configuration and the addition of some specific annotations on the methods whose output or input is being cached.

Dependencies
The first thing you'll need, of course, is at least one running Memcached server. (Installation and usage instructions may be found on the memcached project page.)

In addition to the Simple-Spring-Memcached JAR files, the following libraries must be accessible (if maven is used you can skip it because all libraries will be included automatically):

Spring is an assumed dependency, and this project was built against the 3.0.7.RELEASE version. A Spring library that is 3.0.7.RELEASE compatible must included be on the classpath. For spring-cache module Spring 3.1.3.RELEASE is required.
Two AspectJ libraries are also required, and this project was built against the 1.6.8 versions. These libraries may have version dependencies with your Spring version, so you are free to add whatever versions are necessary to the classpath.
This project uses Simple Logging Facade for Java (SLF4J), and is built against SLF4J, though you are welcome to provide any other implementation.
Next step is to choose one of the available java memcached providers. Using Simple Spring Memcached requires adding only one extra dependency to your project's pom (one of the below providers).

spymemcached
For spymemcached add dependency:

<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>spymemcached-provider</artifactId>
  <version>3.6.0</version>
</dependency>
It uses spymemcached 2.11.7.

xmemcached:
For xmemcached add dependency:

<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>xmemcached-provider</artifactId>
  <version>3.6.0</version>
</dependency>   
It uses xmemcached 2.0.0.

aws-elasticache:
For aws-elasticache add dependency:

<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>aws-elasticache-provider</artifactId>
  <version>3.6.0</version>
</dependency>   
It uses elasticache-java-cluster-client 1.0.61.0.

Configuration
You will need to inform your ApplicationContext of Simple-Spring-Memcached's configuration. This is done with an import configuration directive:

<import resource="simplesm-context.xml" />
The xml file is available in simple-spring-memcached-3.6.0.jar.

Simple-Spring-Memcached also requires an annotation to enable AOP access, which in turn requires the AOP namespace being defined:

<beans xmlns="http://www.springframework.org/schema/beans" 
    xmlns:aop="http://www.springframework.org/schema/aop"
    xsi:schemaLocation="http://www.springframework.org/schema/aop
              http://www.springframework.org/schema/aop/spring-aop-3.0.xsd">

  <aop:aspectj-autoproxy />
       
</beans>
In order to tell Simple-Spring-Memcached about the specifics of your environment, you need to configure default client:

spymemcached:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:aop="http://www.springframework.org/schema/aop"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
           http://www.springframework.org/schema/aop 
           http://www.springframework.org/schema/aop/spring-aop-3.0.xsd">

  <import resource="simplesm-context.xml" />

  <aop:aspectj-autoproxy /> 

  <bean name="defaultMemcachedClient" class="com.google.code.ssm.CacheFactory">
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.spymemcached.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="127.0.0.1:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.CacheConfiguration">
        <property name="consistentHashing" value="true" />
      </bean>
    </property>
  </bean>
</beans>
xmemcached:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:aop="http://www.springframework.org/schema/aop"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
           http://www.springframework.org/schema/aop 
           http://www.springframework.org/schema/aop/spring-aop-3.0.xsd">

  <import resource="simplesm-context.xml" />

  <aop:aspectj-autoproxy />  

  <bean name="defaultMemcachedClient" class="com.google.code.ssm.CacheFactory">
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.xmemcached.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="127.0.0.1:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.CacheConfiguration">
        <property name="consistentHashing" value="true" />
      </bean>
    </property>
  </bean>
</beans>
aws-elasticache:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:aop="http://www.springframework.org/schema/aop"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
           http://www.springframework.org/schema/aop 
           http://www.springframework.org/schema/aop/spring-aop-3.0.xsd">

  <import resource="simplesm-context.xml" />

  <aop:aspectj-autoproxy /> 

  <bean name="defaultMemcachedClient" class="com.google.code.ssm.CacheFactory">
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <!-- it's not possible to connect to AWS memcached from local/developer machine. It will work only when an application 
           is deployed on AWS cloud -->
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="xxxxx.yyyyy.zzzz.cache.amazonaws.com:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
        <property name="consistentHashing" value="true" />
        <!-- in this use static configuration and do not try to fetch configuration of nodes from cluster (auto discovery node feature is disabled) -->
        <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Static}" />
      </bean>
    </property>
  </bean>
</beans>
The consistentHashing parameter refers to a method of choosing to which node a value is written, as implemented in the spymemcached or xmemcached client. The address parameter in addressProvider bean is how you tell the Simple-Spring-Memcached library upon which IPs and ports your Memcached server(s) are listening.

Usage
Any discussion of Memcached usage requires an understanding of keys and values. To get an understanding of this, see this helpful tutorial.

@CacheKeyMethod
In SSM, you are able to identify 'key objects'. These are the objects that Simple-Spring-Memcached will rely upon to generate a (non-namespaced) unique key for referring to values within the cache. For any given key object, it will first be checked if any of its methods are annotated with @CacheKeyMethod. If a @CacheKeyMethod is found, and it conforms to the required signature (no-arg, with an output of type String), this is the method that will be relied upon to generate a unique key. If there is no conforming @CacheKeyMethod, then the basic Object.toString() method will be used. 

Key can be generated using more than one key object. The (non-namespaced) unique key is a concatenation of single keys generated from each key object and joined using '/'.

The Big 9 Annotations
The next 9 annotations are the real meat of this project. These are the annotations that mark where caching is to be applied. There are two dimensions that these annotations cover: cardinality (are we working with a single value with an assigned key, a single value with a calculated key, or a 'multiplexed' (collection) set of values with calculated keys); and usage pattern (read-through, update, or invalidate).

@ReadThroughSingleCache, @ReadThroughMultiCache, @ReadThroughAssignCache
These are the most frequently used annotations. They follow the standard caching flow as follows:

Check if value exists in the cache. If it does, return it and exit cleanly.
If not found in the cache, then ask the underlying method for the data.
Before returning the data, write it out to the cache for future access.
Return the calculated data.
@InvalidateSingleCache, @InvalidateMultiCache, @InvalidateAssignCache
Whereas the ReadThrough*Cache annotations are involved with populating the cache when asked for information, the Invalidate*Cache annotations effectively take information out of the cache. These annotations are useful when you know that a value has been made stale and you want to force it to refresh on the next time it is referenced in a ReadThrough*Cache method.

@UpdateSingleCache, @UpdateMultiCache, @UpdateAssignCache
The Update*Cache annotations can serve as a bit of performance improvement. Unlike the Invalidate*Cache annotations which remove a value from the cache to be looked up again in the future, the Update*Cache annotations force an update to the value in the cache which obviates the need to check the underlying method in a ReadThrough*Cache method.

Counter Annotations
Counters can be use to count methods invocation or user's actions. Memcached store counters as 64-bit no-negative integers.

@ReadCounterFromCache
Reads counter's value from cache. This annotation follows the standard caching flow as follows:

Check if value exists in the cache and can be cast to number. If it does, return it and exit cleanly.
If not found in the cache, then ask the underlying method for the data.
Before returning the data, write it out to the cache (using incr command) for future access.
Return the value (counter).
Annotated method must return one of int, Integer, long or Long.
@IncrementCounterInCache, @DecrementCounterInCache
Those annotations increment or decrement by 1 counter in cache. In case of incrementing if counter doesn't exist in cache it is initialized with 1. Counter value is always no negative number and can't be decrementing below 0.

@UpdateCounterInCache
Similar to @UpdateSingleCache but sets new counter's value in cache. The value used to update counter should be of type int, Integer, long or Long.

Examples
@ReadThroughSingleCache
In this example, we are working with a fairly standard DAO-like pattern:

@ReadThroughSingleCache(namespace = "CplxObj", expiration = 3600)
public ComplexObject getComplexObjectFromDB(@ParameterValueKeyProvider Long complexObjectPk) {
  // ...
  return result;
}
The basic usage is that you've got a primary key (complexObjectPk) and you want to get the corresponding ComplexObject from the DB. This is kind of an expensive operation, and you'd like to do it less frequently because the data rarely changes. So, you slap on the Simple-Spring-Memcached annotation. You assign a (fairly arbitrary) namespace of "CplxObj". (Namespacing this way helps ensure that you don't have cache collisions with another type of object that may have the same primary key.) You tell Simple-Spring-Memcached that they key object (@ParameterValueKeyProvider) is complexObjectPk parameter. And lastly, you tell Simple-Spring-Memcached that you'd like for the value to stick around in the cache for at most 1 hour (3600 seconds).

@InvalidateMultiCache
Here, we deal with another fairly common DAO-like pattern:

@InvalidateMultiCache(namespace = "CplxObj")
public String saveModifiedComplexObjectsToDB(Credentials principal, @ParameterValueKeyProvider List<ComplexObject> complexObjects) {
  // ...
}
This example show off the multiplexing capabilities of SSM. Let's say you made a common change to several of the ComplexObjects, and you want to write them out to the database. This means any previously cache-stored versions of these ComplexObjects will be stale (out-of-date). We use this @InvalidateMultiCache annotation to remove cache copies of that data, which will hopefully require future calls to an @ReadThrough*Cache method to hit the underlying method for a fresh copy of the data. You'll notice that the complexObjects is annotated with @ParameterValueKeyProvider. This is because (in this made-up example) the ComplexObjects either have a method with an @CacheKeyMethod annotation that outputs the primary key, or an implementation of toString() that returns the primary key.

@UpdateAssignCache
This use-case is a bit more contrived than the above DAO-ish examples, but it gets the point across:

@ReturnDataUpdateContent
@UpdateAssignCache(namespace = "CplxObj", assignedKey = "MyFav", expiration = 7200)
public List<Long> resetMyFavoriteComplexObjectPksFromDB() {
  //...
  return results;
}
This @Update*Cache annotations are designed to force an update to the cache. This may be preferable in many cases rather than the invalidate-readthrough pattern, which ends up requiring a later trip back to the underlying method/db. This example also shows how the @*AssignCache annotations work. Instead of relying on input/output values for the key, use an annotation-declared key. The data that gets cached in this scenario is the output data (@ReturnDataUpdateContent). The list of primary keys is stored as a single value under the id "MyFav" within the namespace of "CplxObj".

Looking for more examples?
More examples are in integration test project. By default this project requires 2 memcached instances on 127.0.0.1:11211 and 127.0.0.1:11212. By default in integration tests embedded memcached (jmemcached) instances are used. The project can run with xmemcached or spymemcached:

xmemcached
mvn test -Pxmemcached -Dssm.defaultSerializationType=PROVIDER
spymemcached
mvn test -Pspymemcached -Dssm.defaultSerializationType=PROVIDER
Spring 3.1 Cache Integration
Spring 3.1 introduced new cache abstraction. Out of the box spring provides integration with two storages ConcurrentMap and ehcache. Simple Spring Memcached can be used as another storage. Using SSM users of Spring 3.1 Cache can store data in memcached.

Dependency
Similar to standard usage of SSM you need to choose one of available java memcached providers.

spymemcached:
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>spring-cache</artifactId>
  <version>3.6.0</version>
</dependency>
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>spymemcached-provider</artifactId>
  <version>3.6.0</version>
</dependency>
xmemcached:
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>spring-cache</artifactId>
  <version>3.6.0</version>
</dependency>
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>xmemcached-provider</artifactId>
  <version>3.6.0</version>
</dependency>   
aws-elasticache:
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>spring-cache</artifactId>
  <version>3.6.0</version>
</dependency>
<dependency>
  <groupId>com.google.code.simple-spring-memcached</groupId>
  <artifactId>aws-elasticache-provider</artifactId>
  <version>3.6.0</version>
</dependency>   
Settings
Even if SSM is used only through Spring 3.1 Cache abstraction importing simplesm-context.xml or at least creating of com.google.code.ssm.aop.CacheBase bean is required.

Annotations provided by Spring 3.1 Cache abstraction (@Cacheable and @CachePut) don't allow to pass expiration time. SSM and memcached required expiration time in some operations so it has to be set somehow. The simplest way is to set default expiration time on cache while creating SSMCache object. This expiration will be used in all operations on the cache.

Memcached doesn't support cache zones or cache namespaces, so there's no such operation like clearing only some part of data stored in zone/namespace, only all data stored by memcached instance can be removed. SSM provides concept of cache zone. The name of the cache zone is mapped to the value parameter in Spring Cache annotations. Different cache zones may use common memcached servers. Such overlapping should be avoided because flushing all data from one cache zone removes also some (or all) data from another cache zone that use the same memcached instances. To protect from such case by default @CacheEvict(..., "allEntries" = true) doesn't work. To enable it set allowClear=true on SSMCache.

spymemcached:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context" xmlns:cache="http://www.springframework.org/schema/cache"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.1.xsd
           http://www.springframework.org/schema/cache 
           http://www.springframework.org/schema/cache/spring-cache-3.1.xsd">

  <cache:annotation-driven />
  
  <bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
    <property name="caches">
      <set>
        <bean class="com.google.code.ssm.spring.SSMCache">
          <constructor-arg name="cache" index="0" ref="defaultCache" />
          <!-- 5 minutes -->
          <constructor-arg name="expiration" index="1" value="300" />
          <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false, 
           so we won't flush accidentally all entries from memcached instance -->
          <constructor-arg name="allowClear" index="2" value="false" />
        </bean>
      </set>
    </property>
  </bean>

  <bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
    <property name="cacheName" value="default" />
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.spymemcached.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="127.0.0.1:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.CacheConfiguration">
        <property name="consistentHashing" value="true" />
        <!-- spring can produce keys that contain unacceptable characters -->
        <property name="useBinaryProtocol" value="true" />
      </bean>
    </property>
  </bean>
</beans>
xmemcached:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context" xmlns:cache="http://www.springframework.org/schema/cache"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.1.xsd
           http://www.springframework.org/schema/cache 
           http://www.springframework.org/schema/cache/spring-cache-3.1.xsd">

  <cache:annotation-driven />
  
  <bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
    <property name="caches">
      <set>
        <bean class="com.google.code.ssm.spring.SSMCache">
          <constructor-arg name="cache" index="0" ref="defaultCache" />
          <!-- 5 minutes -->
          <constructor-arg name="expiration" index="1" value="300" />
          <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false, 
           so we won't flush accidentally all entries from memcached instance -->
          <constructor-arg name="allowClear" index="2" value="false" />
        </bean>
      </set>
    </property>
  </bean>

  <bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
    <property name="cacheName" value="default" />
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.xmemcached.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="127.0.0.1:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.CacheConfiguration">
        <property name="consistentHashing" value="true" />
        <!-- spring can produce keys that contain unacceptable characters -->
        <property name="useBinaryProtocol" value="true" />
      </bean>
    </property>
  </bean>
</beans>
aws-elasticache:
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context" xmlns:cache="http://www.springframework.org/schema/cache"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.1.xsd
           http://www.springframework.org/schema/cache 
           http://www.springframework.org/schema/cache/spring-cache-3.1.xsd">

  <cache:annotation-driven />
  
  <bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
    <property name="caches">
      <set>
        <bean class="com.google.code.ssm.spring.SSMCache">
          <constructor-arg name="cache" index="0" ref="defaultCache" />
          <!-- 5 minutes -->
          <constructor-arg name="expiration" index="1" value="300" />
          <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false, 
           so we won't flush accidentally all entries from memcached instance -->
          <constructor-arg name="allowClear" index="2" value="false" />
        </bean>
      </set>
    </property>
  </bean>

  <bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
    <property name="cacheName" value="default" />
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <!-- it's not possible to connect to AWS memcached from local/developer machine. It will work only when an application
             is deployed on AWS cloud -->
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="xxxxx.yyyyy.zzzz.cache.amazonaws.com:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
        <property name="consistentHashing" value="true" />
        <!-- in this use static configuration and do not try to fetch configuration of nodes from cluster (auto discovery node feature is disabled) -->
        <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Static}" />
        <!-- spring can produce keys that contain unacceptable characters -->
        <property name="useBinaryProtocol" value="true" />
      </bean>
    </property>
  </bean>
</beans>
All classes related to integration SSM with Spring Cache (com.google.code.ssm.spring: SSMCache, SSMCacheManager) are included in spring-cache-3.6.0.jar (com.google.code.simple-spring-memcached:spring-cache). This jar is a part of SSM project, it is not a part of Spring project.

Features
Custom expiration time
One expiration time for all elements in cache may be insufficient when one cache stores objects of different domain types. In such case the best solution is defining expiration per annotation but Spring 3.1 Cache doesn't support it out of the box. ExtendedSSMCacheManager overcomes this limitation and allow to pass expiration time as a part of cache name. To define custom expiration on method as a cache name use concatenation of specific cache name, separator (by default #) and expiration e.g.:

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context" xmlns:cache="http://www.springframework.org/schema/cache"
        xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.1.xsd
           http://www.springframework.org/schema/cache 
           http://www.springframework.org/schema/cache/spring-cache-3.1.xsd">

  <cache:annotation-driven />
   
  <bean name="cacheManager" class="com.google.code.ssm.spring.ExtendedSSMCacheManager">
    <property name="caches">
      <set>
        <bean class="com.google.code.ssm.spring.SSMCache">
          <constructor-arg name="cache" index="0" ref="defaultCache" />
          <!-- 5 minutes -->
          <constructor-arg name="expiration" index="1" value="300" />
          <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false, 
          so we won't flush accidentally all entries from memcached instance -->
          <constructor-arg name="allowClear" index="2" value="false" />
        </bean>
      </set>
    </property>
  </bean>

  <bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
    <property name="cacheName" value="default" />
    <property name="cacheClientFactory">
      <bean name="cacheClientFactory" class="com.google.code.ssm.providers.xmemcached.MemcacheClientFactoryImpl" />
    </property>
    <property name="addressProvider">
      <bean class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="127.0.0.1:11211" />
      </bean>
    </property>
    <property name="configuration">
      <bean class="com.google.code.ssm.providers.CacheConfiguration">
        <property name="consistentHashing" value="true" />
      </bean>
    </property>
  </bean>
</beans>
// cache name: default, expiration: 600s instead of default 300s
@Cacheable(value = "default#600", key = "#id")
public User getByPk(int id) {
  // ...
  return result;
}
Alternative cache storage
Simple Spring Memcached despite its name can store cached data not only in memcached. Data may be stored in all cache providers that support memcached protocol (the textual or binary). All those caches can be used also with Spring Cache (through SSM).

Infinispan
Infinispan supports memcached text protocol, so it can be used with SSM instead of (or together with) memcached server. Here you can find more information.

Couchbase
According to documentation Couchbase supports the textual memcached protocol.

Amazon (AWS) ElastiCache
Amazon allow to create Cache Clusters, each comprised of one or more Cache Nodes. Each Cache Cluster is a distributed, in-memory cache that can be accessed using the Memcached protocol. You can use SSM with any of available providers to connect to ElastiCache, just provide address to your instance in CacheFactory e.g.:

 <bean class="com.google.code.ssm.config.DefaultAddressProvider">
     <property name="address" value="xxxxx.yyyyy.cache.amazonaws.com:11211"/>
 </bean>
If you don't want to provide static address of memcached instances but instead use auto discovery feature then choose aws-elsticache-provider and in your CacheFactory provide address to configuration endpoint (addressProvider):

 <bean class="com.google.code.ssm.config.DefaultAddressProvider">
     <!-- set only single address to configuration endpoint -->
     <property name="address" value="xxxxx.yyyyy.cfg.zzzz.cache.amazonaws.com:11211"/>
 </bean>
and set mode to dynamic (configuration):

 <bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
     <!-- use dynamic configuration and fetch configuration of nodes from cluster (auto discovery node feature is enabled) -->
     <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Dynamic}" />
 </bean>
In this mode, the set of cache node endpoints and any updates to it is dynamically managed. The client is initialized with a configuration endpoint and will periodically learn about the cache nodes in the cluster.

Keep in mind that due to Amazon security policy it's not possible to connect to Amazon Cache Cluster (memcached) from local/developer machine. To make it work an application has to be deployed on Amazon.

Additional Information
Exceptions
Great care was taken while writing SSM to preserve the functionality of any surrounding code. If an exception is thrown anywhere in the SSM code, we've gone to great lengths to catch and log (slf4j) as much information as possible from the exception, but we refrain from passing that exception up to the end user.

Serialization
Any of the objects being saved to the cache should implement java.io.Serializable in the very least, but it is highly recommended that you implement java.io.Externalizable in as many classes of the cache data as is possible. Java serialization used by providers (spymemcached or xmemcached) is a default mechanism. 

There are four available serialization types (com.google.code.ssm.api.format.SerializationType):

PROVIDER: the default one, delegate serialization of cached object to memcached client (spymemcached or xmemcached)
JSON: through amazing jackson library, as a part of serialized string object type is stored
JAVA: simple java serialization
CUSTOM: uses custom com.google.code.ssm.providers.CacheTranscoder
Default serialization type
Default seriaization type for each cache is set by com.google.code.ssm.CacheFactory#setDefaultSerializationType. Using SerializationType.CUSTOM as default serialization requires also setting custom transcoder by com.google.code.ssm.CacheFactory#setCustomTranscoder.

Different serialization type per method
Serialization type can be also specified per cached method using @com.google.code.ssm.api.format.Serialization annotation. This annotation overwrite default serialization type set in CacheFactory.

Order of cache advice
Since 3.2.0 SSM cache advice runs before transaction advice. The default SSM cache advice order value is 0. The order can be set in the application context file to any custom value:

<bean class="com.google.code.ssm.Settings">
  <property name="order" value="500" />
</bean>
Contact Us
If you have any questions, feel free to ask them on the Google Group. (UPDATE: Sorry, this link was bad up until 02 Aug '09, because I fat-fingered when creating the Google Group. I incorrectly misspelled it as 'simple-spring-memEcached'. So sorry about that!)

Also, let us know if you are using SSM in your project, and we will list it in on the Wiki.

Comment by lxw...@gmail.com, Dec 2, 2013
com.google.code.ssm.Settings#order what's the meaning?

Comment by project member ragno...@gmail.com, Dec 2, 2013
Using it you can decide if SSM cache interceptors should be invoke before or after other Spring's interceptors like: transaction or security interceptor. This value is used in all SSM cache advices in method getOrder() that is required by org.springframework.core.Ordered interface. The interface defines order of elements in a collection, in this case order of interceptors.

Comment by mmartin2...@gmail.com, Apr 15, 2014
buried in the google groups...

AspectJ proxy is required to make SSM work Caching work only on public methods (on Spring bean) SSM annotations have to be use on class not interface Self invocations are not cached (intercepted)

Comment by bobo2...@gmail.com, May 14, 2014
who can give me a demo about simple-spring-memcached+mybaties3+spring ！！！！！！！！！！！

Comment by project member ragno...@gmail.com, May 14, 2014
What doesn't work for you? Have you looked at https://github.com/batizhao/spring-mybatis-memcached ?

Comment by tr...@meancat.com, Dec 16, 2014
A couple minor issues I had for getting this configuration to work with AWS Elasticache:

Under "Configuration", the XML block for aws-elasticache: the property 'clientMode' is missing a bracket:

<property name="configuration">
    <bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
        <property name="consistentHashing" value="true" />
        <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Dynamic}" />
                                            ^--I added this curly bracket
        <!-- spring can produce keys that contain unacceptable characters -->
        <property name="useBinaryProtocol" value="true" />
    </bean>
</property>
(Maybe this is a Spring4 thing?)

Also, when defining the bean "defaultCache" I had to change the cacheName property to 'default' rather than 'defaultCache', otherwise I'd get errors about how that cache doesn't exist:

<bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
    <property name="cacheName" value="default" />
Comment by project member ragno...@gmail.com, Dec 16, 2014
Thanks for pointing this out. I've fixed it.

Comment by nallangi...@gmail.com, Dec 23, 2014
How to handle the keys with space? Getting the following error

2014-12-23 13:34:10,617 WARN [http-bio-8080-exec-9] spring.SSMCache (put:166) - An error has ocurred for cache hotelPairs and key SimpleKey [st. louis,mo,1,Rating,ASSC]
java.lang.IllegalArgumentException: Key contains invalid characters:  ``SimpleKey [st. louis,mo,1,Rating,ASSC]''
        at net.spy.memcached.util.StringUtils.validateKey(StringUtils.java:74)
        at net.spy.memcached.MemcachedConnection.enqueueOperation(MemcachedConnection.java:847)
        at net.spy.memcached.MemcachedClient.enqueueOperation(MemcachedClient.java:1618)
        at net.spy.memcached.MemcachedClient.asyncStore(MemcachedClient.java:474)
Comment by project member ragno...@gmail.com, Dec 23, 2014
Switch to binary protocol by using: <property name="useBinaryProtocol" value="true" />

Comment by nallangi...@gmail.com, Dec 23, 2014
I was doing it. here is my configuration

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context" xmlns:cache="http://www.springframework.org/schema/cache"
       xsi:schemaLocation="
           http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.1.xsd
           http://www.springframework.org/schema/context
           http://www.springframework.org/schema/context/spring-context-3.1.xsd
           http://www.springframework.org/schema/cache
           http://www.springframework.org/schema/cache/spring-cache-3.1.xsd">

    <cache:annotation-driven />

    <bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
        <property name="caches">
            <set>
                <bean name="ssmCache1" class="com.google.code.ssm.spring.SSMCache">
                    <constructor-arg name="cache" index="0" ref="hotelPairs" />
                    <!-- 5 minutes -->
                    <constructor-arg name="expiration" index="1" value="300" />
                    <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false,
                     so we won't flush accidentally all entries from memcached instance -->
                    <constructor-arg name="allowClear" index="2" value="false" />
                </bean>
                <bean name="ssmCache2" class="com.google.code.ssm.spring.SSMCache">
                    <constructor-arg name="cache" index="0" ref="tripjudge-autocomplete" />
                    <!-- 5 minutes -->
                    <constructor-arg name="expiration" index="1" value="3600" />
                    <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false,
                     so we won't flush accidentally all entries from memcached instance -->
                    <constructor-arg name="allowClear" index="2" value="false" />
                </bean>
            </set>
        </property>
    </bean>

    <bean name="hotelPairs" class="com.google.code.ssm.CacheFactory">
        <property name="cacheName" value="hotelPairs" />
        <property name="cacheClientFactory">
            <bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl" />
        </property>
        <property name="addressProvider" ref="defaultAddressProvider"/>
        <property name="configuration" ref="elastiCacheConfiguration" >
        </property>
    </bean>

    <bean name="tripjudge-autocomplete" class="com.google.code.ssm.CacheFactory">
        <property name="cacheName" value="tripjudge-autocomplete" />
        <property name="cacheClientFactory">
            <bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl" />
        </property>
        <property name="addressProvider" ref="defaultAddressProvider"/>
        <property name="configuration" ref="elastiCacheConfiguration" >
        </property>
    </bean>

    <bean name="defaultAddressProvider" class="com.google.code.ssm.config.DefaultAddressProvider">
        <property name="address" value="XXXXXXXXXXXXXXX:11211" />
    </bean>

    <bean name="elastiCacheConfiguration" class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
        <property name="consistentHashing" value="true" />
        <!-- in this use static configuration and do not try to fetch configuration of nodes from cluster (auto discovery node feature is disabled) -->
        <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Dynamic}" />
        <!-- spring can produce keys that contain unacceptable characters -->
        <property name="useBinaryProtocol" value="true" />
    </bean>


</beans>}}}
Comment by project member ragno...@gmail.com, Dec 23, 2014
It seams that there is a bug in aws-elasticache-cluster-client-memcached-for-java library: https://github.com/amazonwebservices/aws-elasticache-cluster-client-memcached-for-java. When it validates a key it doesn't take into account if the protocol is text or binary.

Comment by nallangi...@gmail.com, Dec 24, 2014
Thamks for your response. What are my options here?

Just to verify I tried with method parameters containing only valid characters(No Spaces). Then also I get this error. I fully didn't understand the wiring but I guess the problem is with org.springframework.cache.interceptor.SimpleKey?.toString(). Is there a way to configure my own key generator that produces custom key.

java.lang.IllegalArgumentException: Key contains invalid characters:  ``SimpleKey [Springfield,MO,1,null,ASSC]''
        at net.spy.memcached.util.StringUtils.validateKey(StringUtils.java:74)
        at net.spy.memcached.MemcachedConnection.enqueueOperation(MemcachedConnection.java:847)
        at net.spy.memcached.MemcachedClient.enqueueOperation(MemcachedClient.java:1618)
        at net.spy.memcached.MemcachedClient.asyncStore(MemcachedClient.java:474)
        at net.spy.memcached.MemcachedClient.set(MemcachedClient.java:905)
        at net.spy.memcached.MemcachedClient.set(MemcachedClient.java:161)
        at com.google.code.ssm.providers.elasticache.MemcacheClientWrapper.set(MemcacheClientWrapper.java:274)
        at com.google.code.ssm.CacheImpl.set(CacheImpl.java:285)
        at com.google.code.ssm.CacheImpl.set(CacheImpl.java:128)
        at com.google.code.ssm.spring.SSMCache.put(SSMCache.java:159)
        at org.springframework.cache.interceptor.CacheAspectSupport$CachePutRequest.apply(CacheAspectSupport.java:459)
        at org.springframework.cache.interceptor.CacheAspectSupport.execute(CacheAspectSupport.java:226)
        at org.springframework.cache.interceptor.CacheAspectSupport.execute(CacheAspectSupport.java:181)
        at org.springframework.cache.interceptor.CacheInterceptor.invoke(CacheInterceptor.java:60)
        at org.springframework.aop.framework.ReflectiveMethodInvocation.proceed(ReflectiveMethodInvocation.java:179)
        at org.springframework.aop.framework.CglibAopProxy$DynamicAdvisedInterceptor.intercept(CglibAopProxy.java:644)
        at com.tripjudge.controller.v1.TripJudgeHotelsController$$EnhancerBySpringCGLIB$$2ef731de.getHotels(<generated>)
        at sun.reflect.GeneratedMethodAccessor120.invoke(Unknown Source)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:606)
        at org.springframework.web.method.support.InvocableHandlerMethod.invoke(InvocableHandlerMethod.java:215)
        at org.springframework.web.method.support.InvocableHandlerMethod.invokeForRequest(InvocableHandlerMethod.java:132)
        at org.springframework.web.servlet.mvc.method.annotation.ServletInvocableHandlerMethod.invokeAndHandle(ServletInvocableHandlerMethod.java:104)
        at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.invokeHandleMethod(RequestMappingHandlerAdapter.java:749)
        at org.springframework.web.servlet.mvc.method.annotation.RequestMappingHandlerAdapter.handleInternal(RequestMappingHandlerAdapter.java:689)
        at org.springframework.web.servlet.mvc.method.AbstractHandlerMethodAdapter.handle(AbstractHandlerMethodAdapter.java:83)
        at org.springframework.web.servlet.DispatcherServlet.doDispatch(DispatcherServlet.java:938)
        at org.springframework.web.servlet.DispatcherServlet.doService(DispatcherServlet.java:870)
        at org.springframework.web.servlet.FrameworkServlet.processRequest(FrameworkServlet.java:961)
        at org.springframework.web.servlet.FrameworkServlet.doGet(FrameworkServlet.java:852)
        at javax.servlet.http.HttpServlet.service(HttpServlet.java:621)
        at org.springframework.web.servlet.FrameworkServlet.service(FrameworkServlet.java:837)
        at javax.servlet.http.HttpServlet.service(HttpServlet.java:728)
        at org.apache.catalina.core.ApplicationFilterChain.internalDoFilter(ApplicationFilterChain.java:305)
Comment by project member ragno...@gmail.com, Dec 26, 2014
I see two solutions: 1. Create a fork of aws-elasticache-cluster-client-memcached-for-java and fix validateKey method. Then use it with SSM instead of original library. 2. As you have suggested you can use custom key generator for Spring Cache: <cache:annotation-driven key-generator="myCustomKeyGenerator" /> <bean id="myCustomKeyGenerator" class="com.mypackage.spring.MyMemcachedCompatibleKeyGenerator" />

If you create a custom generator that will work with memcached please share your code so I can add it to the documentation.

If I can be of any further help we can continue the discussion on SSM mailing list.

Comment by mxi...@riotgames.com, Jan 9, 2015
When I update one thing, I want to invalid all cache related to them. Why it don't work? Is that is a bug because UpdateSingleCache? cannot call another InvalidteSingleCache?? If it don't work, what's best solution for this issue.

@UpdateSingleCache?(namespace = PLAYER_CHAMPION_CACHE, expiration = CACHE_TIME_SEC) @Override public void save(@ParameterValueKeyProvider?(order = 0) String shardId,
@ParameterValueKeyProvider?(order = 1) @ParameterDataUpdateContent? Test test) {
testHibernateDao.saveTest(shardId, test); invalidBestCache(shardId, test.getPlayerId()); invalidTopCache(shardId, test.getPlayerId()); invalidAllCache(shardId, test.getPlayerId());
}
@InvalidateSingleCache?(namespace = BEST_CHAMPIONS_CACHE) private void invalidBestCache(@ParameterValueKeyProvider?(order = 0) String shardId,
@ParameterValueKeyProvider?(order = 1) Long playerId){
logger.debug("Remove best champion cach {} in shard {}", playerId, shardId );
}
@InvalidateSingleCache?(namespace = ALL_CHAMPIONS_CACHE) private void invalidAllCache(@ParameterValueKeyProvider?(order = 0) String shardId,
@ParameterValueKeyProvider?(order = 1) Long playerId){
logger.debug("Remove all champion cach {} in shard {}", playerId, shardId );
}
@InvalidateSingleCache?(namespace = TOP_CHAMPIONS_CACHE) private void invalidTopCache(@ParameterValueKeyProvider?(order = 0) String shardId,
@ParameterValueKeyProvider?(order = 1) Long playerId){
logger.debug("Remove top champion cach {} in shard {}", playerId, shardId );
}
Comment by project member ragno...@gmail.com, Jan 10, 2015
It's because self invocations are not intercepted by Spring. In save method instead of calling this.invalidAllCache call someBean.invalidAllCache.

Comment by xvm...@gmail.com, Mar 15, 2015
the code google will close in future

Comment by project member ragno...@gmail.com, Mar 15, 2015
Yes, so I have to migrate everything to github before next year.

Comment by maanas...@gmail.com, Jun 14, 2015
When i use spring-cache with aws elasticache, I get this error -

WARN  c.g.code.ssm.spring.SSMCache - An error has ocurred for cache defaultCache and key module#1_8250
java.lang.IllegalStateException: Client is not initialized
        at net.spy.memcached.MemcachedClient.checkState(MemcachedClient.java:1623) ~[elasticache-java-cluster-client.jar:na]
        at net.spy.memcached.MemcachedClient.enqueueOperation(MemcachedClient.java:1617) ~[elasticache-java-cluster-client.jar:na]
        at net.spy.memcached.MemcachedClient.asyncStore(MemcachedClient.java:474) ~[elasticache-java-cluster-client.jar:na]
        at net.spy.memcached.MemcachedClient.set(MemcachedClient.java:905) ~[elasticache-java-cluster-client.jar:na]
        at net.spy.memcached.MemcachedClient.set(MemcachedClient.java:161) ~[elasticache-java-cluster-client.jar:na]
        at com.google.code.ssm.providers.elasticache.MemcacheClientWrapper.set(MemcacheClientWrapper.java:274) ~[aws-elasticache-provider.jar:na]
        at com.google.code.ssm.CacheImpl.set(CacheImpl.java:285) ~[simple-spring-memcached.jar:na]
        at com.google.code.ssm.CacheImpl.set(CacheImpl.java:128) ~[simple-spring-memcached.jar:na]
        at com.google.code.ssm.spring.SSMCache.put(SSMCache.java:159) ~[spring-cache.jar:na]
My config is as follows-

<bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
        <property name="caches">
                <set>
                        <bean class="com.google.code.ssm.spring.SSMCache">
                                <constructor-arg name="cache" index="0" ref="defaultMemcachedClient" />
                                <!-- 5 minutes -->
                                <constructor-arg name="expiration" index="1" value="3600" />
                                <!-- @CacheEvict(..., "allEntries" = true) won't work because allowClear is false, 
                                so we won't flush accidentally all entries from memcached instance -->
                                <constructor-arg name="allowClear" index="2" value="false" />
                        </bean>
                </set>
        </property>
        </bean>
        
        <bean name="defaultMemcachedClient" class="com.google.code.ssm.CacheFactory">
                <property name="cacheName" value="defaultCache" />
        <property name="cacheClientFactory">
                <bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl" />
        </property>
                <property name="addressProvider">
                <bean class="com.google.code.ssm.config.DefaultAddressProvider">
                        <property name="address" value="127.0.0.1:11211" />
                </bean>
        </property>
        <property name="configuration">
                <bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
                        <property name="consistentHashing" value="true" />
                        <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Dynamic}" />
                </bean>
        </property>
        </bean>
The same config is working for ssm annotations. It just does not work for spring-cache (@Cacheable) annotations

Comment by project member ragno...@gmail.com, Jun 14, 2015
If you use elasticache provider with node autodiscovery (clientMode dynamic) you cannot connect to local memcached server (127.0.0.1:1121) you have to use name/ip of your aws memcached like: xxxxx.yyyyy.cfg.zzzz.cache.amazonaws.com:11211. I've updated documentation.

Comment by maanas...@gmail.com, Jun 14, 2015
Hi, This is just a defaultAddressProvider. I specify the actual config file by creating a bean in the java code. In my code I use "memcache = new MemcachedClient?(new InetSocketAddress?(memcacheClusterEndPoint, memcacheClusterPort));" where memcacheClusterEndPoint is defined properly. This setup works fine for me when i use memcache without any annotations. So i think the problem is elsewhere.

Comment by project member ragno...@gmail.com, Jun 14, 2015
Please ask your question on simple-spring-memecached@googlegroups.com and provide a configuration that you use.

Comment by phelim1...@gmail.com, Jun 15, 2015
Hi, I was wondering to know, can spring-memcached get different values for same key?

For example. two method has different function, but use the same key {num}.

@Cacheable(value="element", key="#num") 
public int square(int num);
        
@Cacheable(value="element", key="#num") 
public int doubleNum(int num);
In this example, of course we get the same answer, but isn't I want. How can I configure?

And sorry, my english not well. T_T

Comment by project member ragno...@gmail.com, Jun 15, 2015
Please use simple-spring-memecached@googlegroups.com to ask a question. As to your question this is how it's implemented in Spring. It doesn't use by default method's name to distinct a key but it can. In this case just change Cacheable to: @Cacheable(value="element", key=#root.methodName + #num")

Comment by wanghua...@gmail.com, Jul 9, 2015
Hi, when upgrade to 3.6.0, spring 4.1.7, I got this error:

org.springframework.beans.factory.BeanCreationException?: Could not autowire field: private com.google.code.ssm.aop.CacheBase? com.google.code.ssm.CacheFactory?.cacheBase; nested exception is org.springframework.beans.factory.NoSuchBeanDefinitionException?: No qualifying bean of type [com.google.code.ssm.aop.CacheBase?] found for dependency: expected at least 1 bean which qualifies as autowire candidate for this dependency. Dependency annotations: {@org.springframework.beans.factory.annotation.Autowired(required=true)}

If I use 3.5.0, everything is ok. My configuration as follows: <bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">

<property name="caches">
<set>
<bean class="com.google.code.ssm.spring.SSMCache">
<constructor-arg name="cache" index="0" ref="defaultCache" /> <!-- 5 minutes --> <constructor-arg name="expiration" index="1" value="300" /> <!-- @CacheEvict?(..., "allEntries" = true) won't work because allowClear is false,
so we won't flush accidentally all entries from memcached instance -->
<constructor-arg name="allowClear" index="2" value="false" />
</bean>
</set>
</property>
</bean>
<bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
<property name="cacheName" value="ocscache" /> <property name="cacheClientFactory">
<bean name="cacheClientFactory" class="com.google.code.ssm.providers.spymemcached.MemcacheClientFactoryImpl" />
</property> <property name="addressProvider">
<bean class="com.google.code.ssm.config.DefaultAddressProvider">
<property name="address" value="${OCS.host}:11211" />
</bean>
</property> <property name="configuration">
<bean class="com.google.code.ssm.providers.CacheConfiguration">
<property name="consistentHashing" value="true" /> <!-- spring can produce keys that contain unacceptable characters --> <property name="useBinaryProtocol" value="true" />
</bean>
</property>
</bean>
Comment by project member ragno...@gmail.com, Jul 9, 2015
Have you used:

<import resource="simplesm-context.xml" />
<aop:aspectj-autoproxy />
}}} ?
Please use simple-spring-memecached@googlegroups.com to ask a question.
Comment by divyaga...@gmail.com, Aug 7, 2015
Hi,

Here is my configuration

<?xml version="1.0" encoding="UTF-8"?> <beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

xmlns:cache="http://www.springframework.org/schema/cache" xmlns:aop="http://www.springframework.org/schema/aop" xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache-3.2.xsd http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop-3.2.xsd">
<cache:annotation-driven/> <aop:aspectj-autoproxy/> <import resource="simplesm-context.xml"/>
<bean name="cacheManager" class="com.google.code.ssm.spring.SSMCacheManager">
<property name="caches">
<set>
<bean class="com.google.code.ssm.spring.SSMCache">
<constructor-arg name="cache" index="0" ref="defaultCache"/> <!-- 5 minutes --> <constructor-arg name="expiration" index="1" value="300"/> <!-- @CacheEvict?(..., "allEntries" = true) won't work because allowClear is false,
so we won't flush accidentally all entries from memcached instance -->
<constructor-arg name="allowClear" index="2" value="false"/>
</bean>
</set>
</property>
</bean>
<bean name="defaultCache" class="com.google.code.ssm.CacheFactory">
<property name="cacheName" value="default"/> <property name="cacheClientFactory">
<bean name="cacheClientFactory" class="com.google.code.ssm.providers.elasticache.MemcacheClientFactoryImpl"/>
</property> <property name="addressProvider">
<!-- it's not possible to connect to AWS memcached from local/developer machine. It will work only when an application
is deployed on AWS cloud -->
<bean class="com.google.code.ssm.config.DefaultAddressProvider">
<property name="address" value="xxx-xx-xx.xx.usw2.cache.amazonaws.com:11211"/>
</bean>
</property> <property name="configuration">
<bean class="com.google.code.ssm.providers.elasticache.ElastiCacheConfiguration">
<property name="consistentHashing" value="true"/> <!-- in this use static configuration and do not try to fetch configuration of nodes from cluster (auto discovery node feature is disabled) --> <property name="clientMode" value="#{T(net.spy.memcached.ClientMode).Static}"/> <!-- spring can produce keys that contain unacceptable characters --> <property name="useBinaryProtocol" value="true"/>
</bean>
</property>
</bean>
</beans>

Ia m getting the following error

Caused by: org.springframework.beans.factory.BeanCreationException?: Error creating bean with name 'defaultCache': FactoryBean? threw exception on object creation; nested exception is java.lang.NullPointerException?

at org.springframework.beans.factory.support.FactoryBeanRegistrySupport?.doGetObjectFromFactoryBean(FactoryBeanRegistrySupport?.java:173) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.FactoryBeanRegistrySupport?.getObjectFromFactoryBean(FactoryBeanRegistrySupport?.java:126) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.AbstractBeanFactory?.getObjectForBeanInstance(AbstractBeanFactory?.java:1465) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.AbstractBeanFactory?.doGetBean(AbstractBeanFactory?.java:246) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.AbstractBeanFactory?.getBean(AbstractBeanFactory?.java:195) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.DefaultListableBeanFactory?.getBeansOfType(DefaultListableBeanFactory?.java:441) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.DefaultListableBeanFactory?.getBeansOfType(DefaultListableBeanFactory?.java:431) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.context.support.AbstractApplicationContext?.getBeansOfType(AbstractApplicationContext?.java:1182) ~[spring-context-3.2.10.RELEASE.jar:3.2.10.RELEASE] at com.google.code.ssm.aop.CacheBase?.afterPropertiesSet(CacheBase?.java:76) ~[simple-spring-memcached-3.6.0.jar:na] at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory?.invokeInitMethods(AbstractAutowireCapableBeanFactory?.java:1572) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory?.initializeBean(AbstractAutowireCapableBeanFactory?.java:1510) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] ... 103 common frames omitted
Caused by: java.lang.NullPointerException?: null
at com.google.code.ssm.CacheFactory?.isCacheDisabled(CacheFactory?.java:208) ~[simple-spring-memcached-3.6.0.jar:na] at com.google.code.ssm.CacheFactory?.createCache(CacheFactory?.java:189) ~[simple-spring-memcached-3.6.0.jar:na] at com.google.code.ssm.CacheFactory?.getObject(CacheFactory?.java:131) ~[simple-spring-memcached-3.6.0.jar:na] at com.google.code.ssm.CacheFactory?.getObject(CacheFactory?.java:60) ~[simple-spring-memcached-3.6.0.jar:na] at org.springframework.beans.factory.support.FactoryBeanRegistrySupport?.doGetObjectFromFactoryBean(FactoryBeanRegistrySupport?.java:166) ~[spring-beans-3.2.10.RELEASE.jar:3.2.10.RELEASE] ... 113 common frames omitted
Really apprciate any help

Comment by project member ragno...@gmail.com, Aug 7, 2015
Please downgrade to 3.5 or try to change the order in configuration:

<import resource="simplesm-context.xml"/>
<cache:annotation-driven/>
<aop:aspectj-autoproxy/> 
Comment by divyaga...@gmail.com, Aug 12, 2015
I was able to resolve by adding depends-on ="cacheBase"

Thanks

Comment by divyaga...@gmail.com, Aug 12, 2015
Is there a way i can use both aws-elasticache-provider and spymemcached-provider in my project. I want to use this way because i want to use local memcached server for local development and aws elasticache instance for other environments. Looks like the way MemcachedClient? class is packaged in both these jars, my gradle build is bringing only one of MemcachedClient? class into and it is causing the problem..Please let me know if you have a fix for this

Comment by project member ragno...@gmail.com, Aug 12, 2015
Please use mailing group or stackoverflow for questions. AWS client is built upon spymemcached so some classes repeat, try to use xmemcached for local memcached.