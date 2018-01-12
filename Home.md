This tutorial demonstrates how to create and launch an XBotCorePlugin. 
Before starting, make sure you have properly [installed advr-superbuild](https://github.com/ADVRHumanoids/advr-superbuild/wiki#installation), updated your ```.bashrc```, and have [an account on github](https://github.com/). 

## Creating and Running your Plugin

### Plugin Repository
To make your new plugin maintainable and easy to share, it is recommended to keep it in a git repository. Create a [new repository](https://github.com/new) (link requires you to be logged-in) on your github account named `HelloXBotCore`.  

After creating the plugin, clone it into your repos folder (here repos):

    user@user-desktop:~$ cd repos
    user@user-desktop:~/repos$ git clone git@github.com:<YOUR_USERNAME>/HelloXBotCore.git

and we are ready to create the plugin

### Plugin Generation 
The [Quick Start](https://github.com/ADVRHumanoids/XBotCore/wiki/quick-start#quick-start) demonstrates how a plugin is created using ```generate_XBot_Plugin.sh```. We follow this approach and run this script

    user@user-desktop:~/repos$ generate_XBot_Plugin.sh HelloXBotCore 
    user@user-desktop:~/repos$ cd HelloXBotCore && git add *
    user@user-desktop:~/repos$ git commit  

This creates a XBotCore Plugin based on a pre-defined plugin-skeleton.  
The newly created `HelloXBotCore` folder has the following files and folders

    .
    ├── cmake
    │   ├── FindXenomai.cmake
    │   └── MacroYCMInstallLibrary.cmake
    ├── CMakeLists.txt
    ├── include
    │   └── HelloXBotCore
    │       └── HelloXBotCore_plugin.h
    ├── README.md
    └── src
    └── HelloXBotCore_plugin.cpp

***Note*** Limit the length of your plugin name. Names such as 'CartesianImpedanceControl' are too long to work together with Xenomai. 

### Plugin Compilation

In order to make this plugin ready to go, we need to [add it to the superbuild](https://github.com/ADVRHumanoids/advr-superbuild/wiki#creating-a-new-project-in-github-and-adding-it-to-the-superbuild). This requires the superbuild to locate your newly created plugin. 

In `$ROBOTOLOGY_ROOT/cmake/`, create a cmake-file `BuildHelloXBotCore.cmake` with the following contents:

    # HelloXBotCore
    include(YCMEPHelper)
    include(FindOrBuildPackage)

    # files.
    ycm_ep_helper(  HelloXBotCore
                    TYPE GIT
                    STYLE GITHUB
                    REPOSITORY <YOUR_USERNAME>/HelloXBotCore.git
                    COMPONENT external
                )

This file tells describes the location of our newly created plugin.
Then, we need to ensure that the advr-suberbuild configurator can find our plugin. This is achieved by modifying the `CMakelists.txt` located in the projects folder. Open this file (`$ROBOTOLOGY_ROOT/projects/playground/CMakelists.txt`), and add the following at the bottom of the file

    # Compileproject_HelloXBOTCore
    find_or_build_package_with_tag(HelloXBotCore OFF)

Now, we are ready to build `HelloXBotCore`, move to the build folder and open the cmake configuration

    user@user-desktop:~$ cd $ROBOTOLOGY_ROOT/build
    user@user-desktop:~$ROBOTOLOGY_ROOT/build $ ccmake ..

Press `c` to reload all packages. After relaoding the `SUPERBUILD_HelloXBotCore` should be visible. Set its flag, press `c` and finally `g` to generate the Makefile. Then, we can make advr-superbuild
    
    user@user-desktop:~$ROBOTOLOGY_ROOT/build $ make 

or, if advr-superbuild is up-to-date, only build our plugin:

    user@user-desktop:$ROBOTOLOGY_ROOT/build $ make HelloXBotCore


### Running the Plugin

XBotCore loads plugins on launch. To let XBotCore load `HelloXBotCore`, we need to indicate this in its configuration file. For now, let's add our plugin to an existing configuration file `centauro_example.yaml`, which is located in `$ROBOTOLOGY_ROOT/configs/ADVR_shared/user_example`. Open the file and locate the lines:

    XBotRTPlugins:
      plugins: ["HomingExample"] #, "Grasp"] #,"OpenSotIk", "IkRosSMPub", "CirclePublisher"]
      io_plugins: []

These lines indicate which plugins XBotCore will load. Modify the lines such that they read:

    XBotRTPlugins:
      plugins: ["HelloXBotCore"] #, "Grasp"] #,"OpenSotIk", "IkRosSMPub", "CirclePublisher"]
      io_plugins: []


After modification we can start a dummy version of XBotCore and run it. 

    user@user-desktop:$ROBOTOLOGY_ROOT/configs/ADVR_shared/user_example $ roscore 
    user@user-desktop:$ROBOTOLOGY_ROOT/configs/ADVR_shared/user_example $ XBotCore -D centauro_example.yaml

On the terminal you will see something like:

    [success] DUMMY HAL interface found! 
    USER is: <YOUR_USER>
    [success] HelloXBotCore RT plugin found! 
    [success] XBotCommunicationPlugin RT plugin found! 
    [success] XBotLoggingPlugin RT plugin found! 
    [info] Initializing plugin HelloXBotCore
    [info] Initializing plugin 
    [success] Plugin HelloXBotCore initialized successfully!
    [info] Initializing plugin XBotCommunicationPlugin
    [info] Initializing plugin 
    [warning] Filter ON by default, cutoff frequency is 1 Hz
    [success] Plugin XBotCommunicationPlugin initialized successfully!
    [info] Initializing plugin XBotLoggingPlugin
    [info] Initializing plugin 
    [success] Plugin XBotLoggingPlugin initialized successfully!
    [success] Thread XBOT: start looping
    [success] Thread Loader: start looping
    [success] WEB_SERVER INTERFACE found! 
    [info] XBotCore server running at http://127.0.0.1:8081
    [success] Thread XBOT_COMMHANDLER: start looping

Here, we also launched the roscore, as XBotCore will search for it.

## Making your Plugin do something useful
... [Ongoing]