Archivos:

[docker-compose.build.yml](https://github.com/latorredaniel/wiki/blob/main/docker-compose.build.yml)

[Creacion de Wordpress](docker-compose.override.yml)

***

Comandos Docker-Compose

1. Validación:

   docker-compose -f docker-compose.yml -f docker-compose.override.yml config

2. Utiliza el comando permite ejecutar los servicios definidos en ambos archivos (docker-compose.yml y docker-compose.override.yml) de manera simultánea:

   docker-compose -f docker-compose.yml -f docker-compose.override.yml up -d

3. Ejemplo Docker Compose para Microservicios .NET Core docker-compose.build.yml

   docker-compose -f docker-compose.yml -f docker-compose.override.yml -f docker-compose.build.yml up -d

4. Docker Compose para instalacion sólo Kafka

   docker-compose -f docker-compose.eda.yml up -d

5. Conectandose al contenedor en Docker:

   docker exec -it [container-name] bash
   docker exec -it [nombre-del-contenedor] bash

5.1. Podrias ejecutar el siguiente comando para identificar el nombre del contenedor:

   docker ps

5.2. Example: 

   docker exec -it kafka-obsidiandynamics-kafka-ui-stack-kafka-1 bash
   docker exec -it wordpress-docker-kafka-1 bash
   docker exec -it docker-kafka-1 bash