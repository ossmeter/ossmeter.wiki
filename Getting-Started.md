This is a quick start guide to get the OSSMETER platform running from source.

* Start MongoDB. For example:

````Shell
mongod --dbpath /data/db --port 27017
````

* Get the latest version of the code, and checkout the `dev` branch (please don't commit to the `master` branch: see [[Developer Guidelines|developer-style-guidelines]]):

````Shell
git clone https://<YOUR-USERNAME-HERE>@opensourceprojects.eu/git/p/ossmeter/code-0 ossmeter
cd ossmeter
git checkout dev
````

* Open Eclipse and import all projects

* Open `org.ossmeter.platform.osgi/ossmeterfromfeature.product`
  * Click the "validate" icon in the top right of the product configuration editor (it looks like a piece of paper with a tick)
  * If things don't validate, there's something wrong - get in touch :)

* Open the "Launching" tab in the product configuration editor. In the "Program Arguments" text box specify the arguments you wish to run the platform with:
  * `-master` : Spawns a thread in charge of scheduling projects to slaves
  * `-slave` : Spawns a thread that registers with the master and analyses allocated projects
  * `-apiServer` : Starts up the client API on localhost:8182

If you are developing code for the OSSMETER platform, be sure to check out the [[Developer Style Guidelines|developer-style-guidelines]].