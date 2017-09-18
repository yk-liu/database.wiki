# install MongoDB
Download instructions [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/#get-mongodb-community-edition)

make sure you get the community edition.

# run local mongoDB
After installing, my package didn't create any shortcut. Mine's at
> C:\Program Files\MongoDB\Server\3.4\bin

[see also](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-windows/#start-mongodb)

I am using a [online version](https://www.mongodb.com/cloud/stitch) which seems to be doing the same thing.

# install PyMongo
<https://api.mongodb.com/python/current/installation.html>
<https://docs.atlas.mongodb.com/driver-connection/?_ga=2.1394801.1324275338.1505754934-1563559083.1504836953#python-driver-example>

# using PyMongo
<https://api.mongodb.com/python/current/tutorial.html>

```python
import pymongo
import pprint
import datetime
client = pymongo.MongoClient('mongodb://ykliu:<PASSWORD>@dbtest1-shard-00-00-lhy5s.mongodb.net:27017,dbtest1-shard-00-01-lhy5s.mongodb.net:27017,dbtest1-shard-00-02-lhy5s.mongodb.net:27017/test?ssl=true&replicaSet=dbtest1-shard-0&authSource=admin')
```
remember to change `<PASSWORD>` **including the bra-kets** to your password
```

db = client.test_database
collection = db.test_collection

post = {"author": "ykliu",
       "text": "My first blog post!",
        "tags": ["mongodb", "python", "pymongo"],
        "date": datetime.datetime.utcnow()}
posts = db.posts
post_id = posts.insert_one(post).inserted_id
pprint.pprint(posts.find_one({"author": "ykliu"}))
pprint.pprint(posts.find_one({"author": "Hancock"}))
```
Result:
```python
{'_id': ObjectId('59c012cb890517359c63b4e3'),
 'author': 'ykliu',
 'date': datetime.datetime(2017, 9, 18, 18, 39, 7, 97000),
 'tags': ['mongodb', 'python', 'pymongo'],
 'text': 'My first blog post!'}
None
```