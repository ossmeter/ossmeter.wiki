There aren't many style guidelines for the OSSMETER project. However, we do try to keep the names of projects consistent. 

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
