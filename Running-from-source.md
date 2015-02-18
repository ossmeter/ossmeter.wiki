This guide explains how to run the OSSMETER platform from source. It's a more detailed version of the [Validate and Run](https://github.com/ossmeter/ossmeter/wiki/Getting-Started#validate-and-run) section on the [[Getting Started|Getting-Started]] page.

You might be interested in it if you:

* Develop a metric provider
* Develop a manager
* Like to run everything from source no matter the challenge

## Instructions
To begin, grab the code and get set up (see [[Getting Started|Getting-Started]]).

There are two important plugins for running the platform: `org.ossmeter.platform.osgi` and `org.ossmeter.platform.feature`. In particular, there are two important files: `org.ossmeter.platform.osgi/ossmeterfromfeature.product` and `org.ossmeter.platform.feature/feature.xml`.

### feature.xml
This is a typical Eclipse _feature_ ([overview](http://www.vogella.com/tutorials/EclipseFeatureProject/article.html)) that describes all of the plugins required to run the platform. It's unlikely that you'll want to remove anything from there, but if you develop a new plugin (e.g. metric provider, manager, ...) you'll need to add the plugin _and its dependencies_ to the feature.xml file - specifically the "Plug-ins" tab.

### ossmeterfromfeature.product
Once you have updated the `feature.xml` you're almost ready to go. We build and deploy the platform as a _product_ ([overview](http://www.vogella.com/tutorials/EclipseProductDeployment/article.html)), so it's best to use the product for testing as well. You shouldn't need to change the product file - it points at the feature and so any changes in the feature will persist to the product.

#### Validate 
To make sure that the new plugins you added haven't caused any issues, or that you forgot to add a dependency:
* Click the "validate" icon in the top right of the product configuration editor (it looks like a piece of paper with a tick)
* If things don't validate, hopefully the error message will help. Otherwise, log an issue here and we'll take a look.

#### Run
Open the "Launching" tab in the product configuration editor. In the "Program Arguments" text box specify the arguments you wish to run the platform with:
* `-master` : Spawns a thread in charge of scheduling projects to slaves
* `-slave` : Spawns a thread that registers with the master and analyses allocated projects
* `-apiServer` : Starts up the client API on localhost:8182
* `-ossmeterConfig <path-to-config-file>` : Specifies the [[configuration file|Platform-Configuration]] to use

Then click the Play button in the top right of the _editor_. This will create (or update) and run a launch configuration from your product and feature settings. 

#### Package for Deployment
If you to then deploy the platform, e.g. to a server, follow these [[instructions|Deploying-OSSMETER]].



