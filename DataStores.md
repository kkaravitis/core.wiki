# Implementations of [IDataStore](https://github.com/apache/wicket/blob/master/wicket-core/src/main/java/org/apache/wicket/pageStore/IDataStore.java?source=cc) interface
##  Overview

By default Wicket provides [DiskDataStore.java](https://github.com/apache/wicket/blob/master/wicket-core/src/main/java/org/apache/wicket/pageStore/DiskDataStore.java?source=cc) that persists serialized stateful pages in the local disk storage.
When the application is heavily used this may lead to performance regressions.

The modules provided by this project aim to provide better implementations which store the data in memory and may provide replication facilities.

## Modules

### Memcached

Uses [Memcached](http://memcached.org/) as a backend and [spymemcached](https://code.google.com/p/spymemcached/) as a Java driver.

#### Maven

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>wicketstuff-datastore-memcached</artifactId>
    <version>6.13.0</version>
</dependency>

```

### Cassandra

Uses [Apache Cassandra](http://cassandra.apache.org/) as a backend and [cassandra-driver-core](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.datastax.cassandra%22%20AND%20a%3A%22cassandra-driver-core%22) as a Java driver.

Works with Apache Cassandra 1.2+.

#### Maven

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>wicketstuff-datastore-cassandra</artifactId>
    <version>6.13.0</version>
</dependency>

```

### Redis

Uses [Redis](http://redis.io/) as a backend and [spymemcached](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22redis.clients%22%20AND%20a%3A%22jedis%22) as a Java driver.

#### Maven

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>wicketstuff-datastore-redis</artifactId>
    <version>6.13.0</version>
</dependency>

```

### Hazelcast

Uses [Hazelcast](http://www.hazelcast.com/) as a backend and [hazelcast's oficial Java driver](http://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.hazelcast%22%20AND%20a%3A%22hazelcast%22).

#### Maven

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>wicketstuff-datastore-hazelcast</artifactId>
    <version>6.13.0</version>
</dependency>

```


### Common

Provides [SessionQuotaManagingDataStore](https://github.com/wicketstuff/core/blob/master/jdk-1.6-parent/datastores-parent/datastore-common/src/main/java/org/wicketstuff/datastores/common/SessionQuotaManagingDataStore.java?source=cc) - an IDataStore implementation that manages the memory usage by http session. It should be used as a wrapper around another IDataStore implementation.

Additionally this module provides mini testing framework for all other implementations

#### Maven

```xml
<dependency>
    <groupId>org.wicketstuff</groupId>
    <artifactId>wicketstuff-datastore-common</artifactId>
    <version>6.13.0</version>
</dependency>

```
## License

Apache 2.0.
	

## Author

[Martin Grigorov](https://github.com/martin-g)