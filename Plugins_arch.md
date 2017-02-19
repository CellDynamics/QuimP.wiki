The plugins architecture is described in relevant JavaDoc section (uk.ac.warwick.wsbc.QuimP.plugin package). Here is an exemplary approach.

```java
package uk.ac.warwick.wsbc.QuimP.plugin.generatemask;


public class GenerateMask_ implements IQuimpPlugin { // it must implements this interface

    /**
     * Indicate that plugin is run as macro from script. Blocks all UIs.
     */
    private MessageSinkTypes runAsMacro = MessageSinkTypes.GUI;

    /**
     * Default constructor. Empty as plugin is run by {@link #run(String)} method called by IJ
     * because of PlugIn interface
     */
    public GenerateMask_() {
    }

    /**
     * Constructor that allows to provide own file or other parameters. It will be run only by user not IJ.
     * 
     * @param paramFile it can be null to ask user for file or it can be parameters string like that
     *        passed in macro, in form key=value,
     * @see #about()
     */
    public GenerateMask_(String paramFile) {
        run(paramFile); // pass input to run method that will interpret it
    }

    /*
     * (non-Javadoc)
     * 
     * @see uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#setup()
     */
    @Override
    public int setup() {
        // TODO Auto-generated method stub
        return 0;
    }

    /*
     * (non-Javadoc)
     * 
     * @see
     * uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#setPluginConfig(uk.ac.warwick.wsbc.QuimP.
     * plugin.ParamList)
     */
    @Override
    public void setPluginConfig(ParamList par) throws QuimpPluginException {
        paramList = new ParamList(par);
    }

    /*
     * (non-Javadoc)
     * 
     * @see uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#getPluginConfig()
     */
    @Override
    public ParamList getPluginConfig() {
        return paramList;
    }

    /*
     * (non-Javadoc)
     * 
     * @see uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#showUI(boolean)
     */
    @Override
    public void showUI(boolean val) {
    }

    /*
     * (non-Javadoc)
     * 
     * @see uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#getVersion()
     */
    @Override
    public String getVersion() {
        return "See QuimP version";
    }

    /*
     * (non-Javadoc)
     * 
     * @see uk.ac.warwick.wsbc.QuimP.plugin.IQuimpCorePlugin#about()
     */
    @Override
    public String about() {
        return "Generate mask plugin.\n" + "Author: Piotr Baniukiewicz\n"
                + "mail: p.baniukiewicz@warwick.ac.uk\n" + "This plugin supports macro parameters\n"
                + "\tfilenam=path_to_QCONF";
    }

    /*
     * (non-Javadoc)
     * 
     * @see ij.plugin.PlugIn#run(java.lang.String)
     */
    @Override
    public void run(String arg) {
        File paramFile;
        String params;
        IJ.log(new QuimpToolsCollection().getQuimPversion());
        // decode possible params passed in macro or from constructor
        if (arg == null) { // no params from constructor so check if they are passed from macro
            params = Macro.getOptions(); //  get params from macro
        } else { // there are params from constructor, use them. we are not in macro
            params = arg;
        }
        if (params == null) { // passed params were null (no params in macro or passed null) - take relevant action
            paramFile = null;
        } else { // there is something, parse it. It can come from constructor or macro or other way of calling run
            runAsMacro = MessageSinkTypes.CONSOLE; // set errors to console
            String val = Macro.getValue(params, "filename", null); // get one parameter that we expect
            if (val == null) { // if there it is not available - wrong calling
                LOGGER.error("Wrong macro parameter\n" + about()); // display help in this case
                return;
            }
            paramFile = new File(val); // use provided parameter
        }
        // validate registered user
        new Registration(IJ.getInstance(), "QuimP Registration");
        // check whether config file name is provided or ask user for it
        try {
           // run plugin
        } catch (QuimpException qe) { // catch errors from it. They can be displayed in UI or console depending how the plugin has been run
            qe.setMessageSinkType(runAsMacro);
            qe.handleException(IJ.getInstance(), "GenerateMask:");
        } catch (Exception e) { // catch all exceptions here
            LOGGER.debug(e.getMessage(), e);
            LOGGER.error("Problem with running GenerateMask plugin: " + e.getMessage());
        }

    }

}
``` 