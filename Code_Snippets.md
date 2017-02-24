# Code snippets and coding rules..

## Program

### Exceptions
Exceptions can be handled on two levels:

1. Logged to console
1. Logged to GUI

#### Logging to console
Use the following snippet:
```java
try {
;
} catch (Exception e) {
    LOGGER.debug(e.getMessage(), e);
    LOGGER.error("Random Walk Segmentation error: " + e.getMessage(), e);
}
```
It allows to log exception with different details depending on configured logging. Refer to [wiki page](http://www2.warwick.ac.uk/fac/sci/dcs/people/till_bretschneider/quimp/wiki-pages/debugging) for details about external configuration of logger.
## Tests

Use the followings in test class:
```java
static final Logger LOGGER = LoggerFactory.getLogger(HatFilter_Test.class.getName());
static String tmpdir = System.getProperty("java.io.tmpdir") + File.separator;
```
Moreover, try to include program name in every output image produced by test. e.g.
```java
RoiSaver.saveROI(tmpdir + "test_HatFilter_run_2.tif", out);
```
for _HatSnakeFilter_ module. Exact string in name is not relevant here, it just help in filtering those outputs in Jenkins, where all test results are combined in gallery for every job.

## Debug
Use `QuimP.SUPER_DEBUG` to enable additional (usually time consuming) debug:
```java
if (QuimP.SUPER_DEBUG) { // save intermediate results
      LOGGER.debug("Saving intermediate results");
      String tmpdir = System.getProperty("java.io.tmpdir") + File.separator;
      IJ.saveAsTiff(new ImagePlus("", fg1), tmpdir + "fg1_QuimP.tif");
      IJ.saveAsTiff(new ImagePlus("", bg1), tmpdir + "bg1_QuimP.tif");
    }
```
Then, in e.g. runner code set:
```java
  static {
    System.setProperty("logback.configurationFile", "quimp-logback.xml");
    System.setProperty("quimpconfig.superDebug", "true");
  }
```
or in runner configuration in Eclipse:
```
-ea
-Dlogback.configurationFile=quimp-logback.xml
-Dquimpconfig.superDebug=true
```