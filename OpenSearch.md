**1. Ingresamos a la carpeta Opensearch**

```
pwd
```
`/home/dlatorre/opensearch`
```
ls
```
`opensearch-2.19.2-linux-x64.tar.gz`

**2. Descomprimir**

```
tar -xvf opensearch-2.19.2-linux-x64.tar.gz
```

**3. Mover OpenSearch a una ubicación adecuada**

```
mv opensearch-2.19.2 /usr/local/opensearch
```

o

```
mv opensearch-2.19.2 /opt/opensearch
```

**4. Edita archivo opensearch.yml**

```
nano /opt/opensearch/config/opensearch.yml
```

**Modifica los parámetros según tus necesidades, por ejemplo:**

```
# Configuración de red
network.host: 0.0.0.0`
http.port: 9200`

# Seguridad
plugins.security.disabled: true  # Desactiva la seguridad para pruebas (no recomendado en producción)
plugins.security.ssl.http.enabled: false

# Configuración de memoria y rendimiento
node.name: "opensearch-node1"
cluster.name: "opensearch-cluster"

# Descubrimiento de nodos
discovery.type: single-node
```

**Guarda los cambios (CTRL+X, Y, Enter)**

**5. Iniciar OpenSearch**
```
cd /opt/opensearch
```
```
./bin/opensearch
```

**Verificar que OpenSearch está corriendo**
```
curl http://localhost:9200
```

Si ves información sobre OpenSearch, ¡todo está funcionando! 🚀
Si necesitas más detalles, puedes revisar la [documentación oficial](https://docs.opensearch.org/docs/latest/install-and-configure/install-
opensearch/tar/) 


***

```
sudo service opensearch start
ps aux | grep opensearch
/opt/opensearch/bin/opensearch &

```
**Generar Certificado**
```
openssl req -new -x509 -sha256 -days 365 -nodes -out /opt/opensearch/config/root-ca.pem -keyout /opt/opensearch/config/root-ca-key.pem -subj "/CN=Root CA"

ls -l /opt/opensearch/config/root-ca.pem /opt/opensearch/config/root-ca-key.pem

sudo chmod 644 /opt/opensearch/config/root-ca.pem
sudo chmod 644 /opt/opensearch/config/root-ca-key.pem
sudo chown opensearch:opensearch /opt/opensearch/config/root-ca.pem
sudo chown opensearch:opensearch /opt/opensearch/config/root-ca-key.pem

```
```
openssl req -new -x509 -sha256 -days 365 -nodes -out /opt/opensearch/config/esnode.pem -keyout /opt/opensearch/config/esnode-key.pem -subj "/CN=esnode"

```
