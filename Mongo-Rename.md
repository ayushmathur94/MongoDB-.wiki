db.existingCollection.renameCollection("record")

db.existingCollection.remove({})

/user/mongo/bin/mongoimport --host 10.xxx.xx.xxx --port xxxxx -u xxxxx -p xxxxx  --db xyzdatabase  --collection xyzCollection  --file xyzCollectionFile.json


db.xyzCollection.createIndex({"loc.coordinates.0.0" : "2dsphere" })

db.xyzCollection.createIndex({"CAR_NAME" : 1})


 db.xyzCollection.getIndexes()