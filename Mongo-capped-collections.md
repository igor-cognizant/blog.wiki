```
db.createCollection("demo", {capped : true, size : 100, max : 3 })

db.demo.insert({'name' : 'A'})
db.demo.insert({'name' : 'B'})
db.demo.insert({'name' : 'C'})

db.demo.find().pretty()

db.demo.insert({'name' : 'X'})

db.demo.find().pretty()

db.demo.drop() 
```
