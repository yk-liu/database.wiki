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
print(post_id)
pprint.pprint(posts.find_one({"author": "ykliu"}))
pprint.pprint(posts.find_one({"author": "Hancock"}))
```
Result:
```python
59c03cc889051737a8508521
{'_id': ObjectId('59c03cc889051737a8508521'),
 'author': 'yk-liu',
 'date': datetime.datetime(2017, 9, 18, 21, 38, 16, 356000),
 'tags': ['mongodb', 'python', 'pymongo', 'test'],
 'text': 'My first blog post!'}
None
```

# more usages
## insert_one & insert_many
insert is not recommended
```python
result = collection.insert_one(student)
print(result)
print(result.inserted_id)
# result returns <object> adress
# result id returns id
result = collection.insert_many([student1, student2])
print(result)
print(result.inserted_ids)
```

## find_one and find
**there is no find_many()**
```python
result = collection.find_one({'name': 'Mike'})
print(type(result))
# return a dictionary
print(result)
```
```python
results = collection.find({'age': 20})
print(results)
for result in results:
    print(result)
```
> <pymongo.cursor.Cursor object at 0x1032d5128>

> returns a Cursor, which is actually a generator, with next() methods. to learn more, check [Wikipedia](https://en.wikipedia.org/wiki/Lazy_evaluation). This prevents loading all the data into memory using "call-by-need" strategy.

### advanced search
|symbol|meaning|example|
|--|:--:|--|
|$lt|smaller than|{'age': {'$lt': 20}}|
|$gt|greater than|{'age': {'$gt': 20}}|
|$lte|smaller than or equal to|{'age': {'$lte': 20}}|
|$gte|greater than or equal to|{'age': {'$gte': 20}}|
|$ne|not equal to|{'age': {'$ne': 20}}|
|$in|in set|{'age': {'$in': [20, 23]}}|
|$nin|not in set|{'age': {'$nin': [20, 23]}}|

Also it supports [Regular expression](https://en.wikipedia.org/wiki/Regular_expression)

|symbol|meaning|example|-|
|-|-|-|-|
|$regex|Regular expression|{'name': {'$regex': '^M.*'}}|name starts with 'M' |
|$exists|if property exist|{'name': {'$exists': True}}|property 'name' exists|
|$type|type|{'age': {'$type': 'int'}}|type(age)==int|
|$mod|mod|{'age': {'$mod': [5, 0]}}|mod(age,5)=0|
|$text|text search|{'$text': {'$search': 'Mike'}}|text includes string 'Mike'|
|$where|advanced search|{'$where': 'obj.fans_count == obj.follows_count'}|fans number = follows_count|

## count 
```python
count1 = collection.find().count()
count2 = collection.find({'age': 20}).count()
print(count1,count2)
```

## sort
```python
results = collection.find().sort('name', pymongo.ASCENDING)
print([result['name'] for result in results])
```

## delete
```python
result = collection.delete_one({'name': 'Kevin'})
print(result)
print(result.deleted_count)
result = collection.delete_many({'age': {'$lt': 25}})
print(result.deleted_count)
```
## add new fields
**see [here](https://docs.mongodb.com/manual/tutorial/update-documents/#write-op-update)** for a comprehensive tutorial.
And I quote from <https://docs.mongodb.com/manual/tutorial/update-documents/#write-op-updatemany>
> uses the $currentDate operator to update the value of the lastModified field to the current date. If lastModified field does not exist, $currentDate will create the field. See $currentDate for details.


Below I showed an example to manipulating documents in MongoDB,
*added a new field 'status' to all (condition = {}) and set value to 'working'*
```python
import pymongo
import pprint
import datetime
client = pymongo.MongoClient('mongodb://ykliu:ykliudb@dbtest1-shard-00-00-lhy5s.mongodb.net:27017,dbtest1-shard-00-01-lhy5s.mongodb.net:27017,dbtest1-shard-00-02-lhy5s.mongodb.net:27017/test?ssl=true&replicaSet=dbtest1-shard-0&authSource=admin')


db = client.test_database
collection = db.test_collection

post = {"author": "yk-liu",
       "text": "My first blog post!",
        "tags": ["mongodb", "python", "pymongo","test"],
        "date": datetime.datetime.utcnow()}
posts = db.posts
post_id = posts.insert_one(post).inserted_id
print(post_id)

pprint.pprint(posts.find({"author": "ykliu"}))
pprint.pprint(posts.find_one({"author": "Hancock"}))
pprint.pprint(posts.find_one({"author": "ykliu"}))

posts.delete_many({"author": "ykliu"})
pprint.pprint(posts.find_one({"author": "ykliu"}))

item = db.posts.find({"author":'ykliu'})
for i in item:
    pprint.pprint(i)
# here update is used to add a new field 'status' to all (condition = {}) and set value to 'working' 
result = db.posts.update_many({},{"$set":{"status":'working'}})
pprint.pprint(result.matched_count)
pprint.pprint(result.modified_count)
# db.posts.update({"_id" :ObjectId("4e93037bbf6f1dd3a0a9541a") },{$set : {"new_field":1}})
item = db.posts.find({})
for i in item:
    pprint.pprint(i)

pprint.pprint(db.posts.find_one({"author": "yk-liu"}))
```

## other methods
```python
find_one_and_delete()、find_one_and_replace()、find_one_and_update()
```
reference: 

[1]<https://zhuanlan.zhihu.com/p/29435868?>

[2]<http://api.mongodb.com/python/current/api/pymongo/collection.html#pymongo.collection.Collection.insert_one>

