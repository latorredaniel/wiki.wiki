## Ingresamos a la carpeta del componente Opensearch

`pwd`

/home/dlatorre/opensearch

`ls`

opensearch-2.19.2-linux-x64.tar.gz

## Descomprimir

`tar -xvf opensearch-2.19.2-linux-x64.tar.gz`

## Mover OpenSearch a una ubicación adecuada

`mv opensearch-2.19.2 /usr/local/opensearch`

o

`mv opensearch-2.19.2 /opt/opensearch`

## Configurar OpenSearch
Edita el archivo de configuración:

`nano /usr/local/opensearch/config/opensearch.yml`

## Modifica los parámetros según tus necesidades, por ejemplo:

`network.host: 0.0.0.0`

`http.port: 9200`

# Configuración de red
network.host: 0.0.0.0
http.port: 9200

# Seguridad
plugins.security.disabled: true  # Desactiva la seguridad para pruebas (no recomendado en producción)

# Configuración de memoria y rendimiento
node.name: "opensearch-node1"
cluster.name: "opensearch-cluster"

# Descubrimiento de nodos
discovery.type: single-node



Guarda los cambios (CTRL+X, Y, Enter).

## Iniciar OpenSearch

cd /usr/local/opensearch

`./bin/opensearch`


## Verificar que OpenSearch está corriendo

curl http://localhost:9200

Si ves información sobre OpenSearch, ¡todo está funcionando! 🚀

Si necesitas más detalles, puedes revisar la [documentación oficial](https://docs.opensearch.org/docs/latest/install-and-configure/install-
opensearch/tar/) 

