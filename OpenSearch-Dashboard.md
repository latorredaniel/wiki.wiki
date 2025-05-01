**1. Ingresamos a la carpeta Opensearch dashborad**
```
cd /home/dlatorre/osdashboard
```
**2. Descomprimir componente**
```
sudo tar -xvf tar -xvf opensearch-dashboards-2.19.2-linux-x64.tar.gz
```
**3. Mover OpenSearch a una ubicación adecuada**
```
sudo mv opensearch-dashboards-2.19.2 /opt/osdashboard
```
```
cd /opt/osdashboard
```

**4. Editar Archivo opensearch-dashboards.yml**
```
nano /opt/osdashboard/config/opensearch-dashboards.yml
```
```
opensearch.security.enabled: false
```

**4. Ejecutar opensearch-dashboards dentro de la carpeta bin**
```
./bin/opensearch-dashboards
```
**5. Validar**
```
http://localhost:5601
```
