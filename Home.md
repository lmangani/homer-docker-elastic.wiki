### Test Ride:
```
docker run -tid --name homer5 -e ELASTIC="http:\/\/10.20.30.40:9200" \
-p 80:80 -p 9060:9060/udp qxip/homer-docker-elastic
```


#### ES Template:
```curl -XPUT localhost:9200/_template/hsp_template --data @homer-es-template.json```
* ```homer-es-template.js```
```json
{
  "template": "homer-*",
    "mappings" : {
    "_default_" : {
       "_all" : {"enabled" : true, "omit_norms" : true},
       "dynamic_templates" : [ {
             "string_fields" : {
               "match" : "*",
               "match_mapping_type" : "string",
               "mapping" : {
                 "type" : "string", "index" : "analyzed", "omit_norms" : true,
                   "fields" : { "raw" : {"type": "string", "index" : "not_analyzed", "ignore_above" : 256}}
               }
             }
       }, {
          "geo_fields" : { "mapping": { "type": "geo_point" }, "match" : "geopoint" }
       }, {
          "ts_fields" : { "mapping" : { "type" : "date" }, "match" : "timestamp" }
       }, {
          "ip_fields" : { "mapping" : { "type" : "ip" }, "match" : "ip" }
       } ]
       }
    }
}
```

