# Mongo

"Anything" I had to faced when worked with Mongo.

## Connect

```
mongo --host localhost:27017 \
    -u "root" -p "example" \
    --authenticationDatabase "admin"
```

## Execute command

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