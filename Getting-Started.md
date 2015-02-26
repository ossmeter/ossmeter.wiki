This is a quick start guide to get the OSSMETER platform running from source.

### Start MongoDB
You can download MongoDB from the [MongoDb website](http://www.mongodb.org/downloads).

Instructions for starting mongo can be found in the MongoDB [manual](http://docs.mongodb.org/manual/). For example:

````Shell
mongod --dbpath /data/db --port 27017
````

### Get the Code
Get the latest version of the code, and checkout the `dev` branch (please don't commit to the `master` branch: see [[Developer Guidelines|developer-guidelines]]):

If you are using __Linux / OS X__:
````Shell
git clone https://github.com/ossmeter/ossmeter.git ossmeter
cd ossmeter
git checkout dev
````

If you are using __Windows__ you need to do things differently due to Windows' long file name limit. In the Git shell:
````Shell
mkdir ossmeter
cd ossmeter
git init
git config core.longpaths true
git add remote origin https://github.com/ossmeter/ossmeter.git
git fetch
git checkout dev
````

### Setup Eclipse
Open Eclipse and import all projects from the top level directory of the OSSMETER code.

### Validate and Run
Open `org.ossmeter.platform.osgi/ossmeterfromfeature.product`
  * Click the "validate" icon in the top right of the product configuration editor (it looks like a piece of paper with a tick)
  * If things don't validate, there's something wrong - get in touch :)

Open the "Launching" tab in the product configuration editor. In the "Program Arguments" text box specify the arguments you wish to run the platform with:
  * `-master` : Spawns a thread in charge of scheduling projects to slaves
  * `-slave` : Spawns a thread that registers with the master and analyses allocated projects
  * `-apiServer` : Starts up the client API on localhost:8182

If you are developing code for the OSSMETER platform, be sure to check out the [[Developer Guidelines|developer-guidelines]].

### Other Things
If you want to run the Rascal source code metrics, you also need to have the following programs installed:

* Git
* SVN
* Maven
