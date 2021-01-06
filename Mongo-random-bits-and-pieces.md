"Anything" I had to faced when worked with Mongo.

## Connect

```
mongo --host localhost:27017 \
    -u "root" -p "example" \
    --authenticationDatabase "admin"

# or connect to specific collection
mongo "mongodb://localhost:27017/json-storage-db" \
    -u "root" -p "example" \
    --authenticationDatabase "admin"
```

## Run a shell command using docker 

Use a docker image to execute a mongo shell command against a mongo server running locally.

```bash
docker run -it --rm --net="host" mongo \
    /bin/bash -c "mongo -u 'root' -p 'example' --authenticationDatabase 'admin' --eval 'printjson(db.serverStatus())'"
```

## Check database status

```bash
db.serverStatus()

# or using mongo shell
mongo -u 'root' -p 'example' \
    --authenticationDatabase 'admin' \
    --eval 'printjson(db.serverStatus())'
```

## Get database names

```shell
db.getMongo().getDBNames()

# or using mongo shell
mongo --host localhost:27017 \
    -u "root" -p "example" \
    --authenticationDatabase "admin" \
    --eval "printjson(db.getMongo().getDBNames())"
```

## Get collection names

```shell
mongo "mongodb://localhost:27017/json-storage-db" \
    -u "root" -p "example" \
    --authenticationDatabase "admin" \
    --eval "printjson(db.getCollectionNames())"
```


## Delete all documents from a collection

```shell
db.records.remove({});

# or
db.getCollection("_keyvault").remove({});

# or
mongo "mongodb://localhost:27017/json-storage-db" \
    -u "root" -p "example" \
    --authenticationDatabase "admin" \
    --eval "printjson(db.getCollection(\"_keyvault\").remove({}))"
```

## Get documents from a collection with underscore in name

```shell
db.getCollection("_keyvault").find();
```