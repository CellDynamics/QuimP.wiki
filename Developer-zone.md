# Developer zone

## Logging

By default QuimP uses _log4j2_ framework and logs only warnings and errors to *stderr*. To change this behaviour one can provide his own configuration file (in _xml_ format compatible with _log4j2_) or use one of default configurations included in QuimP package. For example to get more informative logs, run Fiji as:

```sh
./ImageJ-linux64 -Dquimp.debugLevel=qlog4j2.xml -- --java-home $JAVA_HOME
``` 

The first part of the command, ```-Dquimp.debugLevel=qlog4j2.xml``` sets Java system property for Java runtime environment used to start Fiji. The `qlog4j2.xml` is build-in _log4j_ configuration that logs everything above _DEBUG_ to console and file located in ```${sys:java.io.tmpdir}/QuimpLogs```. Anything after separator `--` relates to ImageJ/Fiji<sup>[1](#link1)</sup>.

### Links

[1]<a name="link1"></a> http://imagej.net/Java_Options