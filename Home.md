### Test Ride:
```
docker run -tid --name homer5 -e ELASTIC="http:\/\/10.20.30.40:9200" \
-p 80:80 -p 9060:9060/udp qxip/homer-docker-elastic
```


#### ES Template:
```curl -XPUT localhost:9200/_template/hsp_template --data @homer-es-template.json```
* [homer-es-template](https://github.com/lmangani/homer-docker-elastic/blob/master/data/homer-es-template.json)