There aren't many guidelines for the OSSMETER project. However, we do try to keep the names of projects consistent, and have a simple branching model to manage the workflow.

# Git Branching Model

We use a fairly simple branching model for the development of OSSMETER. There are two main branches:

* `master` : production quality code. The general rule of thumb is that __you should not push code here__. One of the guys at York (who are responsible for the integration of all work packages) will push from `dev` to `master` when happy that the code has been thoroughly tested. They will then also tag the commit with a release number.
* `dev`	: The main working branch. Try not to commit temporary or experimental code here - it should be largely working, and preferably everything should compile.

When developing new features, consider creating a branch for the new feature, which you can then merge into dev. This will allow you to commit experimental/broken code without affecting other people working off the `dev` branch.


# Naming Conventions
All projects/packages should start with `org.ossmeter`.

## Metric Providers
Metric providers should, where possible, be contained in their own plugins. The plugins and their packages should adhere to these naming conventions: 

* Transient metrics: `org.ossmeter.metricprovider.trans.<metric-name>`
* Historical metrics: `org.ossmeter.metricprovider.historical.<metric-name>`

You can add extra levels after `trans` and `historical`, e.g. `trans.bugs.` or `historical.newsgroups.`.

## Information Source Managers

Project/package names: `org.ossmeter.platform.<source-kind>.<source-name>` (e.g. `org.ossmeter.platform.vcs.git`)

where `<source-kind> == vcs | cc | bts `

If you develop a new source-kind, please follow the same structures.

### Data models

Project/package names: `org.ossmeter.repository.model.<source-kind>.<source-name>` (e.g. `org.ossmeter.repository.model.bts.bugzilla`)
