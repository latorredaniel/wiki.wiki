1. Validación

`docker-compose -f docker-compose.yml -f docker-compose.eda.yml -f docker-compose.inventory.yml config`

2. Instalacion docker-compose: Kafka & BD Inventory

`docker-compose -f docker-compose.eda.yml -f docker-compose.inventory.yml up -d`