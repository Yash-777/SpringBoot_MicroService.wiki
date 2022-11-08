#### [Apache Kafka® is an event streaming platform](https://kafka.apache.org/11/documentation.html) <sup>Pub-sub (publish-subscribe) system, Message Broker System</sup> <sup>[Download `2.12 ZooKeeper + Kafka`](DOWNLOAD)</sup>
Apache Kafka is an open-source distributed event streaming platform used by thousands of companies for high-performance data pipelines, streaming analytics, data integration, and mission-critical applications.

```
Message: Small to medium sized piece of data (Array of Bytes)   [Fire the Request and Forget the response]
Producer: An application that sends messages to Kafka.
Consumer: Receives data from
Topic: Unique Name of the kafka stream 
Broker: Is a Kafka server, Producer/Consumer users Broker to share messages
```

-----

Kafka uses ZooKeeper so you need to first start a ZooKeeper server if you don't already have one. You can use the convenience script packaged with kafka to get a quick-and-dirty single-node ZooKeeper instance.

```
.\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
```
Now start the Kafka server:
```
.\bin\windows\kafka-server-start.bat .\config\server.properties
```

#### Setting up a [multi-broker cluster](https://kafka.apache.org/11/documentation.html#quickstart_multibroker) (Kafka Server/nodes/Broker)
| Configuration | Server |
| :-- | :-- |
| config/server-1.properties:<br />    broker.id=1<br />    listeners=PLAINTEXT://:9093<br />    log.dir=/tmp/kafka-logs-1 | `.\bin\windows\kafka-server-start.bat .\config\server-1.properties`|
| config/server-2.properties:<br />    broker.id=1<br />    listeners=PLAINTEXT://:9094<br />    log.dir=/tmp/kafka-logs-2 | `.\bin\windows\kafka-server-start.bat .\config\server-2.properties`|

The broker.id property is the unique and permanent name of each node in the cluster. We have to override the port and log directory only because we are running these all on the same machine and we want to keep the brokers from all trying to register on the same port or overwrite each other's data.

----
STS: New Spring Starter Project - Dependencies Spring Web, Kafka <sup>[youtube](https://www.youtube.com/watch?v=WOPPG5tyApg&ab_channel=CodeDecode)</sup>

application.yml

```yml
spring:
  kafka:
    producer:
      bootstrap-servers: localhost:9092
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
```

| Producer | Consumer |
| :-- | :-- |
| @Service<br />public class KafkaProducer {<br /><br />	@Autowired<br />	private KafkaTemplate<String, String> kafkaTemplate;<br /><br />	public void sendMessageToTopic(String message) {<br />		kafkaTemplate.send("MyTopic1", message);<br />	}<br />} | @Service<br />public class KafkaListner {<br /><br />	@KafkaListener(topics = "MyTopic1", groupId = "MyGroup-group1")<br />	public void listenToCodeDecodeKafkaTopic(String messageReceived) {<br />		System.out.println("Message received is " + messageReceived);<br />	}<br />} |

Commands to start Zookeeper(mangaes the Kafka cluster) and Kafka :
```cmd
 .\bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties
.\bin\windows\kafka-server-start.bat .\config\server.properties 
```

What is Kafka
Apache Kafka is publish-subscribe based fault tolerant messaging system. It is fast, scalable and distributed by design.

It was initially thought of as a message queue and open-sourced by LinkedIn in 2011. Its community evolved Kafka to provide key capabilities:
Publish and Subscribe to streams of records, like a message queue.
Storage system so messages can be consumed asynchronously. Kafka writes data to a scalable disk structure and replicates for fault-tolerance. Producers can wait for write acknowledgments.
Stream processing with Kafka Streams API, enables complex aggregations or joins of input streams onto an output stream of processed data.

Traditional messaging models are queue and publish-subscribe. In a queue, each record goes to one consumer. In publish-subscribe, the record is received by all consumers.

Pros of Kafka
Loose coupling — Neither service knows about each other regarding data update matters.

Durability — Guarantees that the message will be delivered even if the consumer service is down. Whenever the consumer gets up again, all messages will be there.

Scalability — Since the messages get stored in a bucket, there is no need to wait for responses. We create asynchronous communication between all services.

Flexibility — The sender of a message has no idea who is going to consume it. Meaning you can easily add new consumers (new functionality) with less work.


Cons of Kafka
Semantics — The developer needs to have a deep understanding of the message flow as its strict requirements. Complex fallback approaches may take place.

Message Visibility — You must track all those messages to allow you to debug whenever a problem occurs. Correlation IDs may be an option.



---


> Can Redis replace Kafka?
Redis is used if you want to deliver messages instantly to the consumer and you can live up with data loss, and the amount of data to deal is less. Kafka can be used when you're looking for reliability, high throughput, fault-tolerant, and volume of data is huge.

-----

> What is Apache Kafka? <sup>[aws.amazom](https://aws.amazon.com/msk/what-is-kafka/)</sup>

Apache Kafka is a distributed data store optimized for ingesting and processing streaming data in real-time. Streaming data is data that is continuously generated by thousands of data sources, which typically send the data records in simultaneously. A streaming platform needs to handle this constant influx of data, and process the data sequentially and incrementally.

Kafka provides three main functions to its users:

 * Publish and subscribe to streams of records
 * Effectively store streams of records in the order in which records were generated
 * Process streams of records in real time
 * Kafka is primarily used to build real-time streaming data pipelines and applications that adapt to the data streams. It combines messaging, storage, and stream processing to allow storage and analysis of both historical and real-time data.  

> Why would you use Kafka? <br/>
> Kafka is used to build real-time streaming data pipelines and real-time streaming applications. A data pipeline reliably processes and moves data from one system to another, and a streaming application is an application that consumes streams of data. For example, if you want to create a data pipeline that takes in user activity data to track how people use your website in real-time, Kafka would be used to ingest and store streaming data while serving reads for the applications powering the data pipeline. Kafka is also often used as a message broker solution, which is a platform that processes and mediates communication between two applications.

> How does Kafka work?

Kafka combines two messaging models, queuing and publish-subscribe, to provide the key benefits of each to consumers. Queuing allows for data processing to be distributed across many consumer instances, making it highly scalable. However, traditional queues aren’t multi-subscriber. The publish-subscribe approach is multi-subscriber, but because every message goes to every subscriber it cannot be used to distribute work across multiple worker processes. Kafka uses a partitioned log model to stitch together these two solutions. A log is an ordered sequence of records, and these logs are broken up into segments, or partitions, that correspond to different subscribers. This means that there can be multiple subscribers to the same topic and each is assigned a partition to allow for higher scalability. Finally, Kafka’s model provides replayability, which allows multiple independent applications reading from data streams to work independently at their own rate.

> Queuing

![image](https://user-images.githubusercontent.com/17373064/200615982-45393082-0e24-4446-8a9f-2915fdd12f16.png)

> Publish-Subscribe

![image](https://user-images.githubusercontent.com/17373064/200615639-1f87217c-abf2-4e44-be55-a8bb2e2ccff3.png)
