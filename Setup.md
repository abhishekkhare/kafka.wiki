1. Visit the Kafka download page to install the most recent version (0.9 as of this writing).
2. Extract the binaries into a software/kafka folder. For the current version it's software/kafka_2.11-0.9.0.0.
3. Change your current directory to point to the new folder.
4. Start the Zookeeper server by executing the command: `./bin/zookeeper-server-start.sh ./config/zookeeper.properties`
5. New terminal window
6. Start the Kafka server by executing: `./bin/kafka-server-start.sh ./config/server.properties `
7. New terminal window
8. Create a test topic that you can use for testing: `./bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic HelloKafkaTopic`
9. Start a simple console consumer that can consume messages published to a given topic, such as `./bin/kafka-console-consumer.sh --zookeeper localhost:2181 --topic HelloKafkaTopic --from-beginning`
10. Start up a simple producer console that can publish messages to the test topic: `./bin/kafka-console-producer.sh --broker-list localhost:9092 --topic HelloKafkaTopic`
11. Try typing one or two messages into the producer console. Your messages should show in the consumer console.
