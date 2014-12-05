Deployment is performed using Eclipse's product deployment process.
Checkout [Vogella's tutorial](http://www.vogella.com/tutorials/EclipseProductDeployment/article.html) for a good introduction.

The product configuration file is found at `platform/org.ossmeter.platform.osgi/ossmeterfromfeature.product`.

## Configure the Target Platform of your Eclipse
https://wiki.eclipse.org/Building#Preferred_way_of_using_the_.22DeltaPack.22

## Product export wizard
- Be sure to click the "Export for multiple platforms" option
- For Ubuntu servers, check "linux (gtk x86 64)"

## Gotchas
- Ensure that any plugins that access files have the "unpacked" flag set to true in the features definition file. (this is for the classifiers and the third party libsvm)