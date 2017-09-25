# Download

<https://www.mongodb.com/download-center?ct=atlasheader#community>

# Set up
## Windows
There will be no shortcut created. Find the `mongod.exe` at `C:\Program Files\MongoDB\Server\3.4`
in powershell,type 
```
cd "C:\Program Files\MongoDB\Server\3.4"
./bin/mongo
```
Or you can add it to your PATH variable sing
```
$env:PATH += ";C:\Program Files\MongoDB\Server\3.4\bin"
```
And type 
```
mongo
```
Wherever you are.
 
You should see
```
MongoDB shell version v3.4.9
connecting to: mongodb://127.0.0.1:27017
2017-09-25T15:51:16.056-0700 W NETWORK  [thread1] Failed to connect to 127.0.0.1:27017 after 5000ms milliseconds, giving up.
2017-09-25T15:51:16.057-0700 E QUERY    [thread1] Error: couldn't connect to server 127.0.0.1:27017, connection attempt failed :
connect@src/mongo/shell/mongo.js:237:13
@(connect):1:6
exception: connect failed
```
And you can connect to your server using
```
mongo -u <user> -p <pass> --host <host> --port 28015
```

#

















