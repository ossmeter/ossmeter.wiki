## Platform

## Client API

## OSSMETER Web Application
#### Configuring MongoDB to use "localhost" doesn't work
Response to issue [#3](../issues/3).

In Debian (and potentially other linux flavours), localhost resolves to 127.0.1.1 (http://www.debian.org/doc/manuals/debian-reference/ch05.en.html#_the_hostname_resolution). By default MongoDB is bound to 127.0.0.1, so you need to change the "mongo.default.host" parameter in conf/application.conf from localhost to 127.0.0.1.

#### Getting "com.mongodb.MongoException: can't find a master"
This is related to the above, and is in response to issue #5.

The problem is that Mongo has trouble resolving DNS names. Try hardcoding the IP address in the application.conf (mongo.host). We got around it by changing /etc/hosts to point our machine name to 127.0.0.1. Other useful info here: http://stackoverflow.com/questions/16592215/connect-to-remote-mongodb-replica-set-when-replica-set-connect-to-each-other-on

#### Adding the first user in the local Web Application 

When running the Web Application for the first time in a local OSSMETER installation, there are no Users, and to create one some steps are needed:

1) Request an invitation using an email in the Web Application;

2) Use a MongoDB management tool (e.g. Robomongo) to access the DB;

3) Go to Users->Collections->invites; This will have all the emails that requested an invitation in the Web App. Edit the one that has the email used to request the invitation, changing the status from “NOT SENT” to “SENT” and copy the “token”;

4) Go to the web browser and enter the following url: http://localhost:9000/register?key=TOKEN replacing the TOKEN for the one you retrieved from MongoDB

5) Then you have to create a password for your account;
