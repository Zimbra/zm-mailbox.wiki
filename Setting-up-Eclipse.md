# Overview

This document details how to setup Eclipse Oxygen as your primary IDE for ZCS development.

# Repository setup

Choose a location on your filesystem to checkout the source:

    mkdir -p ~/Projects/Zimbra
    cd ~/Projects/Zimbra

Clone the zm-zcs repository:

    git clone git@github.com:Zimbra/zm-zcs.git
    cd zm-zcs
    git checkout develop

Create `eclipse-ivysettings.xml` inside the `zm-zcs` directory to hold the Ivy settings. This file is used by both Eclipse and Intelli-J in the Ivy Plugin to configure where it stores any dependencies downloaded or created during the build process.

*Note*: You may have to update the path to match your directory structure. **Replace `${user.home}` with your home directory if necessary.** If you are not running on Mac OS X update the path prefix accordingly. The path **_MUST_** be absolute.

    <?xml version="1.0" encoding="UTF-8"?>
    <ivysettings>
    <property name="httpclient.version" value="4.5.8"/>
    <property name="httpclient.httpcore.version" value="4.4.11"/>
    <property name="httpclient.async.version" value="4.1.4"/>
    <property name="jetty.version" value="9.4.18.v20190429"/>
    <property name="dom4j.version" value="2.1.1"/>
    <property name="com.google.guava.version" value="28.1-jre"/>
    <settings defaultResolver="chain-resolver" />
      <caches defaultCacheDir="/Users/<username>/.ivy2/cache"/>
      <resolvers>
        <chain name="chain-resolver" returnFirst="true">
          <filesystem name="local">
            <artifact pattern= "${user.home}/.zcs-deps/[organisation]/[module]/[module]-[revision].[ext]" />
            <artifact pattern= "${user.home}/.zcs-deps/[organisation]-[revision].[ext]" />
            <artifact pattern= "${user.home}/.zcs-deps/[organisation].[ext]" />
          </filesystem>
          <ibiblio name="maven" m2compatible="true" usepoms="false"/>
          <url name="zimbra">
            <artifact pattern="https://files.zimbra.com/repository/[module]/[artifact]-[revision].[ext]" />
            <artifact pattern="https://files.zimbra.com/repository/[module]/[artifact].[ext]" />
            <artifact pattern="https://files.zimbra.com/repository/[organisation]/[module]/[module]-[revision].[ext]" />
          </url>
        </chain>
        <!-- 'build-tmp' resolver is not part of the chain and is used only for packaging war files -->
        <!--
        <filesystem name="build-tmp">
          <artifact pattern="${build.tmp.dir}/[module]-[revision].[ext]" />
        </filesystem>
        <filesystem name="build-dist">
          <artifact pattern="${dist.dir}/[module]-[revision].[ext]" />
        </filesystem>
        -->
      </resolvers>
    </ivysettings>

Clone the zm-mailbox repository and checkout the branch that you would wish to work for:

    git clone git@github.com:Zimbra/zm-mailbox.git      # If you have a GitHub Account
    git clone https://github.com/Zimbra/zm-mailbox.git  # Anonymous clone
    git checkout develop

Compile the zm-mailbox repo using following link:

    https://github.com/Zimbra/zm-mailbox/wiki/How-to-set-up-development-environment-for-zm-mailbox-repository

Note: If you wish to contribute back to the project you will need to fork the repository and submit pull requests from your fork.

Once cloned locally you can proceed to setup the Eclipse by following the process below:

## Installing Ivy Plugin

1. Open Eclipse Marketplace

    ![alt text](./images/EclipseMarketplaceMenu.png)

1. Search for Apache IvyDE

    ![alt text](./images/EclipseMarketplaceIvy.png)

1. Install Apache IvyDE

   Push the **install** button and **confirm**.
   ![alt text](./images/EclipseMarketplaceIvyConfirm.png)  


   Update the radio button to `I accept..` and push the **Finish** button to install IvyDE.

   ![alt text](./images/EclipseMarketplaceIvyAgree.png)

   Push the **install anyway** button when prompted by the security warning.

   ![alt text](./images/EclipseMarketplaceSecurityWarning.png)

   Push the **Restart Now** button when prompted to finish the installation:

   ![alt text](./images/EclipseRestart.png)

1. Update Ivy Settings

   Open the `Eclipse Preferences` menu:

   ![alt text](./images/EclipsePreferences.png)

   Select the `Ivy / Settings` submenu:

   ![alt text](./images/EclipsePrerencesIvySubmenu.png)

   Push the **File System...** button and navigate to `~/ProjectsZimbra/zm-zcs/` and select the `eclipse-ivysettings.xml` file:

   ![alt text](./images/EclipsePreferencesIvySelection.png)

   Push the **Open** button to select the `eclipse-ivysettings.xml`.

   *Note*: If you don't have one of these files please re-read from the beginning and following the instructions titled: `Repository setup`

   ![alt text](./images/EclipsePreferencesIvyFile.png)

   Push the **Apply and Close** button.

## Creating a Workspace

1. Open Eclipse Oxygen.
1. Create a new empty workspace:
   Recommend using '~/Projects/Zimbra'.

    ![alt text](./images/NewWorkspace.png)

1. Eclipse welcome screen

    ![alt text](./images/EclipseWelcome.png)

    Close the welcome screen.

1. Eclipse main window will then appear:

    ![alt text](./images/EclipseMain.png)

## Import `zm-zcs` into the workspace

1. Add `zm-zcs` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)


    ![alt text](./images/EclipseNewJavaProject.png)

    Unselect `Use default location` push **Browse** and navigate to `~/Projects/Zimbra` and select `zm-zcs`:

    ![alt text](./images/EclipseNewProjectSelectZM-ZCS.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectFinishZmZCS.png)

    Push **Finish** to add the `zm-zcs` project to the workspace.

    ![alt text](./images/EclipseWorkspace1.png)

## Import `zm-mailbox` into the workspace

### Import `native` into the workspace

1. Add `zm-mailbox/native` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)

    ![alt text](./images/EclipseNewJavaProject.png)

    Push **Browse** and navigate to `~/Projects/Zimbra/zm-mailbox` and select `native`:

    ![alt text](./images/EclipseNewProjectSelectMailboxNative.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectFinishMailboxNative.png)

    Push **Finish** to add the `zm-zcs` project to the workspace.

    ![alt text](./images/EclipseWorkspace2.png)

1. Inform the Ivy subsystem of the new `native` project:

    Expand the `native` folder and **right click** on the `ivy.xml` file.

    ![alt text](./images/EclipseMailboxNativeIvy.png)

    Push **Finish** to update the Ivy dependencies.

    ![alt text](./images/EclipseIvyFinish.png)

### Import `common` into the workspace

1. Add `zm-mailbox/common` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)

    ![alt text](./images/EclipseNewJavaProject.png)

    Push **Browse** and navigate to `~/Projects/Zimbra/zm-mailbox` and select `common`:

    ![alt text](./images/EclipseNewProjectSelectMailboxCommon.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectMailboxCommon.png)

    Push **Next** to update `common` project settings:

    ![alt text](./images/EclipseProjectMailboxCommonSettings.png)

    Push the **Projects** tab to switch to the  `common` project settings:

    ![alt text](./images/EclipseProjectMailboxCommonProjects.png)

    The `zm-mailbox/common` project depends on the `zm-mailbox/native` project.
    Click on the **Add...** button and select the `native` project and push **OK**.

    ![alt text](./images/EclipseProjectMailboxCommonProjectDeps.png)

    ![alt text](./images/EclipseProjectMailboxCommonProjectDepsFinish.png)

    Push **Finish** to add the `zm-mailbox/common` project to the workspace.

    ![alt text](./images/EclipseWorkspace3.png)

1. Inform the Ivy subsystem of the new `common` project:

    Expand the `common` folder and **right click** on the `ivy.xml` file.

    ![alt text](./images/EclipseMailboxCommonIvy.png)

    Push the **Add Ivy Library...** menu option:

    ![alt text](./images/EclipseIvyFinish.png)

    Push **Finish** to update the Ivy dependencies.

    ![alt text](./images/EclipseWorkspace4.png)

### Import `soap` into the workspace

1. Add `zm-mailbox/soap` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)

    ![alt text](./images/EclipseNewJavaProject.png)

    Push **Browse** and navigate to `~/Projects/Zimbra/zm-mailbox` and select `soap`:

    ![alt text](./images/EclipseNewProjectSelectMailboxSoap.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectMailboxSoap.png)

    Push **Next** to update `soap` project settings:

    ![alt text](./images/EclipseProjectMailboxSoapSettings.png)

    Select the `soapdocs/src/java` and `soapdocs/src/java-test`.

    ![alt text](./images/EclipseProjectMailboxSoapSource.png)
    
    **Right click** and select `Remove from Build Path`
    
    ![alt text](./images/EclipseProjectMailboxSoapSourceRemoval.png)


    Push the **Projects** tab to switch to the  `soap` project settings:

    ![alt text](./images/EclipseProjectMailboxSoapProjectDepsAdd.png)

    The `zm-mailbox/soap` project depends on the `zm-mailbox/native` and `zm-mailbox/common` projects.
    Click on the **Add...** button and select the `native`, and `common` projects and push **OK**.

    ![alt text](./images/EclipseProjectMailboxSoapProjectDeps.png)
 
    ![alt text](./images/EclipseProjectMailboxSoapProjectDepsFinish.png)

    Push **Finish** to add the `zm-mailbox/soap` project to the workspace.

    ![alt text](./images/EclipseWorkspace5.png)

1. Inform the Ivy subsystem of the new `soap` project:

    Expand the `soap` folder and **right click** on the `ivy.xml` file.

    ![alt text](./images/EclipseMailboxSoapIvy.png)

    Push the **Add Ivy Library...** menu option:

    ![alt text](./images/EclipseIvyFinish.png)

    Push **Finish** to update the Ivy dependencies.

    ![alt text](./images/EclipseWorkspace6.png)

### Import `client` into the workspace

1. Add `zm-mailbox/client` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)

    ![alt text](./images/EclipseNewJavaProject.png)

    Push **Browse** and navigate to `~/Projects/Zimbra/zm-mailbox` and select `client`:

    ![alt text](./images/EclipseNewProjectSelectMailboxClient.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectMailboxClient.png)

    Push the **Projects** tab to switch to the `client` project settings:

    ![alt text](./images/EclipseProjectMailboxClientProjectDepsAdd.png)

    The `zm-mailbox/client` project depends on the `zm-mailbox/native`, `zm-mailbox/common`,  and `zm-mailbox/soap` projects.
    Click on the **Add...** button and select the `native`, `common`, and `soap` projects and push **OK**.

    ![alt text](./images/EclipseProjectMailboxClientProjectDeps.png)
 
    ![alt text](./images/EclipseProjectMailboxClientProjectDepsFinish.png)

    Push **Finish** to add the `zm-mailbox/client` project to the workspace.

    ![alt text](./images/EclipseWorkspace7.png)

1. Inform the Ivy subsystem of the new `soap` project:

    Expand the `soap` folder and **right click** on the `ivy.xml` file.

    ![alt text](./images/EclipseMailboxClientIvy.png)

    Push the **Add Ivy Library...** menu option:

    ![alt text](./images/EclipseIvyFinish.png)

    Push **Finish** to update the Ivy dependencies.

    ![alt text](./images/EclipseWorkspace8.png)


### Import `store` into the workspace

1. Add `zm-mailbox/store` as a **new** Java project:

    ![alt text](./images/EclipseFileNewJavaProject.png)

    ![alt text](./images/EclipseNewJavaProject.png)

    Push **Browse** and navigate to `~/Projects/Zimbra/zm-mailbox` and select `store`:

    ![alt text](./images/EclipseNewProjectSelectMailboxStore.png)

    Push **Open** to complete the selection.

    ![alt text](./images/EclipseProjectMailboxStore.png)

    Push **Next** to update `store` project settings:

    ![alt text](./images/EclipseProjectMailboxStoreSettings.png)

    Push the **Projects** tab to switch to the `store` project settings:

    ![alt text](./images/EclipseProjectMailboxStoreProjects.png)

    The `zm-mailbox/store` project depends on the `zm-mailbox/native`, `zm-mailbox/common`,  `zm-mailbox/soap`, and `zm-mailbox/client` projects.

    Click on the **Add...** button.

    ![alt text](./images/EclipseProjectMailboxStoreProjectDeps.png)

    Select the `native`, `common`, `soap`, and `client` projects and push **OK**.
 
    ![alt text](./images/EclipseProjectMailboxStoreProjectDepsFinish.png)

    Push **Finish** to add the `zm-mailbox/store` project to the workspace.

    ![alt text](./images/EclipseWorkspace9.png)

1. Inform the Ivy subsystem of the new `store` project:

    Expand the `store` folder and **right click** on the `ivy.xml` file.

    ![alt text](./images/EclipseMailboxStoreIvy.png)

    Push the **Add Ivy Library...** menu option:

    ![alt text](./images/EclipseIvyFinish.png)

    Push **Finish** to update the Ivy dependencies.

    ![alt text](./images/EclipseWorkspace10.png)

## Configuring remote debugger

   Eclipse supports debugging remotely over port 9999 to the Zimbra `docker-zcs-dev-machine` development container.

   *Note*: These instructions assume that the `docker-zcs-dev-machine` container is running locally and is therefore accessible over localhost:9999.  If this does not match your development environment please fill in the hostname and port that fits your environment.

1. Adding a debug runtime configuration

   Click on the `Run` menu option and select `Debug Configurations`.

   ![alt text](./images/EclipseRunMenuDebugConfigurations.png)

   The `Debug Configurations` dialog will appear:

   ![alt text](./images/EclipseRunConfigurations.png)

   You will want to double-click on the `Remote Java Applications` item in the left column.
   This will create a new configuration which you may name.

   ![alt text](./images/EclipseRemoteDebuggerDockerZcsDevMachine.png)

### If you still find errors in workspace

    Select Project, right-click properties

    Go to Java Compiler and check compliance level is set to 1.8
    
    





   

   

   