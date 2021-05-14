  ###  Download   

  * Navigate to /opt (You can choose different location), Make sure you have java installed

    `  sudo wget https://mirrors.estointernet.in/apache/kafka/2.7.0/kafka_2.13-2.7.0.tgz`

  ### Setup
  * Extract the tgz file

    `  sudo tar -zxvf kafka_2.13-2.7.0.tgz `
  * Make the changes in the configuration files

      `cd kafka_2.13-2.7.0/config`

      `vi zookeeper.properties `

      `vi consumer.properties `

      `vi server.properties `

      `vi producer.properties `

      `vi connect-log4j.properties `

  * Navigate to bin folder

    `  cd /opt/kafka_2.13-2.7.0/bin/`
    
  ### Further Operations

  * Start Zookeeper

    `./zookeeper-server-start.sh ../config/zookeeper.properties `

  * Start Kafka Server

    `  ./kafka-server-start.sh ../config/server.properties `

  * Create a topic

      `bin/kafka-topics.sh --create --topic quickstart-events --bootstrap-server localhost:9092`

      `bin/kafka-topics.sh --describe --topic quickstart-events --bootstrap-server localhost:9092`

  * Cosumer/Producer console

    `  bin/kafka-console-producer.sh --topic quickstart-events --bootstrap-server localhost:9092`

      `bin/kafka-console-consumer.sh --topic quickstart-events --from-beginning --bootstrap-server localhost:9092`

      `bin/kafka-console-consumer.sh --topic quickstart-events  --bootstrap-server localhost:9092`

      `bin/kafka-console-consumer.sh --topic quickstart-events --offset=2 --bootstrap-server localhost:9092`

      `bin/kafka-console-consumer.sh --topic quickstart-events --offset -1 bootstrap-server localhost:9092`

      `bin/kafka-console-consumer.sh --topic quickstart-events --offset earliest bootstrap-server localhost:9092`
     
      `bin/kafka-topics.sh --describe --zookeeper zookeeperhost:2181 --topic myTopic`

      `bin/kafka-topics.sh --describe --zookeeper zookeeperhost:2181 --topic quickstart-events`

      `bin/kafka-console-consumer.sh --topic quickstart-events  --bootstrap-server localhost:9092`
