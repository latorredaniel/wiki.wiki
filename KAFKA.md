Docker Compose KAFKA

[docker-compose.eda.yml](docker-compose.eda.yml)
***

1.- Instalar kafka en Docker-Compose

    docker-compose -f docker-compose.eda.yml up -d

2.- Conectandose al contenedor en Docker

    docker exec -it [container-name] bash
    docker exec -it [nombre-del-contenedor] bash

2.1 Podrias ejecutar el siguiente comando para identificar el nombre del contenedor

    docker ps

2.2 Example: 

    docker exec -it kafka-obsidiandynamics-kafka-ui-stack-kafka-1 bash
    docker exec -it wordpress-docker-kafka-1 bash
    docker exec -it docker-kafka-1 bash

3- Ingresar a la ruta

    cd opt
    ls
    cd kafka_2.12-2.3.0
    ls
    cd bin
    ls

4.- Listar Tópico 

4.1.- Entorno Linux

    ./kafka-topics.sh --bootstrap-server localhost:9092 --list

4.2.- Entorno Windows

    kafka-topics.bat --bootstrap-server localhost:9092 --list

5.- Creación de Tópicos

    ./kafka-topics.sh --bootstrap-server localhost:9092 --topic topic-demo --create --partitions 3 --replication-factor 1
    ./kafka-topics.sh --bootstrap-server localhost:9092 --topic topic-client --create --partitions 1 --replication-factor 1	


6.- Producer: Enviar mensaje a través del tópico creado

    ls

6.1 kafka-console-producer.sh (este es el comando que utilizaremos para enviar un mensaje) Kafka 2.1x - :

    ./kafka-console-producer.sh --broker-list localhost:9092 --topic topic_demo

    Kafka 2.2x +

    ./kafka-console-producer.sh --bootstrap-server localhost:9092 --topic topic_demo


7.- Consumer: Recibir mensaje a través del tópico creado

	# kafka-console-consumer.sh

	./kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic topic_demo