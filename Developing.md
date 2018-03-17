Here are the **general guidelines** for setting up for developing the plugin. 

Obviously there are other ways that you can set up developing plugins, but since JetBrains has already got workflows which streamline developing their own plugins using their own tools, we'll roll with that.

The same may apply for other PyCharm plugin development.

# Result

* PyCharm Community **and** Professional Editions installed
* IntelliJ Idea (Community Edition) installed
* Git installed
* MayaCharm repository cloned

# How To

For steps 1 and 2, you can use the Jetbrains Toolbox to quickly and easily install them.

## 1. Install IntelliJ Idea

The community edition will be sufficient, install it.

## 2. Install PyCharms

You'll need both professional and community installed **even if you intend to just develop for community edition**.

The professional edition will be used as the main SDK, but you can choose which ones to use when running/testing.

## 3. Install Git

Probably already installed on Linux. On Windows, you'll have to download and install it manually.

## 4. Fork and clone MayaCharm

Fork the MayaCharm repository on GitHub to your own account, then clone it from your own fork.

## 5. Open MayaCharm repository in IntelliJ Idea

Open the cloned MayaCharm folder in IntelliJ Idea.

Once opened, you will notice the "Project SDK is not defined" warning.

![Project SDK is not defined](img/ProjectSDK_not_defined.png)

## 6. Install Jetbrains Java SDK

We'll use the official ones provided by Jetbrains using their "JB SDK Bintray Downloader"

1. Navigate to `File` >  `Settings...` >  `Plugins`.
2. Click `Install JetBrains plugin...`, search for "bin".
   ![Bintray install](img/bintray_install.png)
3. Install the "JB SDK Bintray Downloader" plugin, after which Idea will require a restart.
4. After the restart, go to `Help` >  `Find Action...`.
5. Search for "bin", then run the "Get JB SDK from Bintray" action
   ![Bintray action](img/bintray_action.png)   
6. Select the latest JDK available, press "Download" then "Install". After which Idea will require a restart.
   ![Bintray download](img/bintray_download.png)

## 7. Setup MayaCharm SDK

After the JDK is installed:

1. Click on the "Setup SDK" action in the warning banner
   ![Setup_sdk_click](img/setup_sdk.gif)
2. Click "Configure" in the "Select Project SDK" dialog.
3. Click "+" in the "Configure JDK" dialog, then click "JDK".
4. The JDK you installed previously should now show, use that one.
   ![Setup_jdk_click](img/setup_jdk.gif)
5. Click "+" in the "Configure JDK" dialog, then click "IntelliJ Platform Plugin SDK".
6. Use the install folder for PyCharm Professional edition
   ![Setup_pycharm_p_click](img/setup_pycharm_p.gif)
7. Click "+" in the "Configure JDK" dialog, then click "IntelliJ Platform Plugin SDK".
8. Use the install folder for PyCharm Community edition
   ![Setup_pycharm_c_click](img/setup_pycharm_c.gif)
9. Click OK, then select the PyCharm Professional for project SDK, then OK again.
   ![Setup_ok_click](img/setup_ok.gif)

Then while Idea is indexing the code, we'll double check the run/debug configurations:

1. Click on the configurations drop down box > `Edit configurations...`
2. For the JRE configuration of "Community Edition", make sure it is the PyCharm Community SDK you previously set up.
3. For the JRE configuration of "Professional Edition", make sure it is the PyCharm Professional SDK you previously set up.
   
![Setup_configs_click](img/setup_configs.gif)

## 8. Run!

Click on the run or debug button next to the configurations drop down box.

PyCharm should open with our version of MayaCharm.