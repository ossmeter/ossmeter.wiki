## Platform

## Client API

## OSSMETER Web Application
#### Configuring MongoDB to use "localhost" doesn't work
Response to issue [#3](../issues/3).

In Debian (and potentially other linux flavours), localhost resolves to 127.0.1.1 (http://www.debian.org/doc/manuals/debian-reference/ch05.en.html#_the_hostname_resolution). By default MongoDB is bound to 127.0.0.1, so you need to change the "mongo.default.host" parameter in conf/application.conf from localhost to 127.0.0.1.

#### Getting "com.mongodb.MongoException: can't find a master"
This is related to the above, and is in response to issue #5.

The problem is that Mongo has trouble resolving DNS names. Try hardcoding the IP address in the application.conf (mongo.host). We got around it by changing /etc/hosts to point our machine name to 127.0.0.1. Other useful info here: http://stackoverflow.com/questions/16592215/connect-to-remote-mongodb-replica-set-when-replica-set-connect-to-each-other-on

