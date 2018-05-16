This article is not a tutorial to create plugins, it goes through the process to successfully create large plugins for publication.

### Before you start
- document correctly the goal of your plugin, talk to PM and a developer
- discuss the scope of a minimal first version
- discuss general architecture with a developer
- do not reimplement complex processing already done by DSS (for example SQL generation), if we don't have an API, talk to a developer (it does not mean we'll add if for you of course :) )
- if you need additional functionality from DSS or a relatively independent library, consult R&D to discuss a proper API and the possibility to integrate to DSS
- make sure there is no licensing issue

### Coding
 - Read and follow the [naming policy](https://github.com/dataiku/dataiku-contrib/wiki/Plugins:-naming-policy)
 - Read and follow [coding best practices](https://github.com/dataiku/dataiku-contrib/wiki/Plugins:-coding-best-practices)

### Before asking for a full review
- finish ALL things that should be implemented, remove ALL dead code (logging is okay)
- test reasonably your stuff. What if you have unexpected inputs (incorrect, too large, too small, empty dataset, int vs float, etc) You DON'T need to handle fully all cases but if possible it's better to fail with "Not implemented: parameter a should be positive" than with a cryptic message.
- test with python 3 if possible. It doesn't mean all plugins must work both with python 2 and 3, especially when you use a specific library available only with python 3 but try to make it work for both versions of python. 
- do not continue to commit without telling reviewers before, even if the review takes a long time (which it should not...)

### Before and after technical review
- create a project on a shared DSS instance that demonstrates all the functionalities of the plugin
- have functional reviews from colleagues and users
- plan an internal meeting to demo it (Demo Tuesday or else)


### Publication
- go through the [publication checklist](https://github.com/dataiku/dataiku-contrib/wiki/Plugins:-publication)