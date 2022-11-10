

> [STEP 1: GET KAFKA](https://kafka.apache.org/quickstart#quickstart_download)

[Download](https://www.apache.org/dyn/closer.cgi?path=/kafka/3.3.1/kafka_2.13-3.3.1.tgz) the latest Kafka release and extract it:

```cmd
$ tar -xzf kafka_2.13-3.3.1.tgz
$ cd kafka_2.13-3.3.1
```

----

> STEP 2: START THE KAFKA ENVIRONMENT <sup>NOTE: Your local environment must have Java 8+ installed.</sup>

Apache Kafka can be started using ZooKeeper or KRaft.

**Kafka with ZooKeeper**

Run the following commands in order to start all services in the correct order:
```
# Start the ZooKeeper service
$ bin/zookeeper-server-start.sh config/zookeeper.properties
```
Open another terminal session and run:
```
# Start the Kafka broker service
$ bin/kafka-server-start.sh config/server.properties
```
Once all services have successfully launched, you will have a basic Kafka environment running and ready to use.

-----

[Step 3: Create a topic](https://kafka.apache.org/11/documentation.html#quickstart_createtopic)
Let's create a topic named "test" with a single partition and only one replica:
```
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
```
We can now see that topic if we run the list topic command:
```cmd
bin/kafka-topics.sh --list --zookeeper localhost:2181
test
```
Alternatively, instead of manually creating topics you can also configure your brokers to auto-create topics when a non-existent topic is published to.

----

[Producers](https://kafka.apache.org/11/documentation.html#intro_producers)
Producers publish data to the topics of their choice. The producer is responsible for choosing which record to assign to which partition within the topic. This can be done in a round-robin fashion simply to balance load or it can be done according to some semantic partition function (say based on some key in the record). More on the use of partitioning in a second!

[Consumers](https://kafka.apache.org/11/documentation.html#intro_consumers)
Consumers label themselves with a consumer group name, and each record published to a topic is delivered to one consumer instance within each subscribing consumer group. Consumer instances can be in separate processes or on separate machines.

If all the consumer instances have the same consumer group, then the records will effectively be load balanced over the consumer instances.

If all the consumer instances have different consumer groups, then each record will be broadcast to all the consumer processes.

![image](https://user-images.githubusercontent.com/17373064/201183033-75f6dbda-f012-4bc1-952d-be9830d98013.png)
