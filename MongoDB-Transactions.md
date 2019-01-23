Mongodb Transaction support requires Replica sets

Setting up Mongodb replica sets locally(2 mongo nodes):
1. Open 2 Mongodb instances 
 ```mongod --port 27017 --replSet rs```
 ```mongod --port 27018 --dbpath /var/lib/mongodb1 --replSet rs```
2. On mongo shell add replica set config
 ```var cfg = {
	"_id" : "rs",
	"version" : 1,
        "protocolVersion": 1;
	"members" : [
		{
			"_id" : 0,
			"host" : "127.0.0.1:27017",
			"priority" : 10
		},
		{
			"_id" : 1,
			"host" : "127.0.0.1:27018",
			"priority" : 6
		}
	]
   }
```

Once config is set start your replica set using following commands
```rs.initiate(cfg, { force: true })```
```rs.reconfig(cfg, { force: true })```

To test your replica sets type 
``` rs.status() ```

Now you can connect to your mongoDb replicaSet using 
```mongodb://127.0.0.1:27017,127.0.0.1:27018/test?replicaSet=rs``` uri.
