# Developer zone

## General information

The process of building is controlled by *pom.xml* that performs the following actions:

1. Modifies the property file *quimpconfig.properties* setting there locations for user manual and changelog available from the quimP menus.
2. Generate full site with statistics and changelog - this goal is related to local Trac instance and may not work when it is not available.
3. *pom.xml* supports profiles:
  * development - set user manual to *snapshot* and use mocked filters
  * installation - produce clean jar without dependencies, user manual points to *release*
  * uber-release - produce jar with dependencies and manual points to *release*
  * uber-snapshot - produce jar with dependencies and manual points to *snapshot*

## Documentation

The QuimP uses [Doxygen](http://www.stack.nl/~dimitri/doxygen/) tool as main developer documentation builder. It works under the same principles as JavaDoc, nevertheless both systems are not fully compatible. Doxygen significantly extends JavaDoc by offering nice features like e.g. UML diagrams or caller/callee diagrams. Current QuimP developer documentation is built using both systems (JavaDoc by Maven, Doxygen doc by external script *generateDoc.sh*) but in JavaDoc one can find many unsupported tags that have not been processed correctly. These documentations are available in locations:

* [Doxygen](http://quimp.linkpc.net/html/doxygen/index.html) - includes also this wiki pages
* [JavaDoc](http://quimp.linkpc.net/html/apidocs/)   

## Description of QuimP structure

*Most of these links should be accessed from [Doxygen documentation](http://quimp.linkpc.net/html/doxygen/index.html) because of specific features used for documenting the source code that are not supported by GitHub wiki*

* [About](Readme) - Readme file
* [BOA Plugin](BOA) - How QuimP works - free notes about
* [Snake Plugin Interface](SnakePlugin) - Description of plugin interface
* [Handling configuration](ConfigurationHandling) - Saving and loading various configurations
* [Binary segmentation](BinarySeg) - About segmentation directly from black-white masks

### Development environment

* [Useful Tools](UsefulTools) - Exemplary scripts that may be useful during development
* [Logging](Logging) - Some about logging
* [User manual](Manual) - Description of relations between QuimP project an user manual project
* [Exceptions in code](Exceptions) - How to use them

