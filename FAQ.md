## Platform

## Client API

## OSSMETER Web Application
#### Configuring MongoDB to use "localhost" doesn't work
Response to issue [#3](../issues/3).

In Debian (and potentially other linux flavours), localhost resolves to 127.0.1.1 (http://www.debian.org/doc/manuals/debian-reference/ch05.en.html#_the_hostname_resolution). By default MongoDB is bound to 127.0.0.1, so you need to change the "mongo.default.host" parameter in conf/application.conf from localhost to 127.0.0.1.

