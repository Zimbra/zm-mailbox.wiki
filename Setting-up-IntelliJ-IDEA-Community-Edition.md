# Overview

This document details how to setup IntelliJ as your primary IDE for ZCS development.

# Repository setup

Choose a location on your filesystem to checkout the source:

    mkdir -p ~/Projects/Zimbra
    cd ~/Projects/Zimbra

Clone the zm-zcs repository:

    git clone git@github.com:Zimbra/zm-zcs.git

Create `eclipse-ivysettings.xml` inside the `zm-zcs` directory to hold the Ivy settings. This file is used by both Eclipse and Intelli-J in the Ivy Plugin to configure where it stores any dependencies downloaded or created during the build process.

*Note*: You will have to update the path to match your directory structure. Replace *\<username\>* with your username. If you are not running on Mac OS X update the path prefix accordingly. The path **_MUST_** be absolute.

    <?xml version="1.0" encoding="UTF-8"?>
    <ivysettings>
    <settings defaultResolver="chain-resolver" />
      <caches defaultCacheDir="/Users/<username>/.ivy2/cache"/>
      <resolvers>
        <chain name="chain-resolver" returnFirst="true">
          <filesystem name="local">
            <artifact pattern= "/Users/<username>/.zcs-deps/[organisation]/[module]/[module]-[revision].[ext]" />
            <artifact pattern= "/Users/<username>/.zcs-deps/[organisation]-[revision].[ext]" />
            <artifact pattern= "/Users/<username>/.zcs-deps/[organisation].[ext]" />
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


Clone the zm-mailbox repository:

    git clone git@github.com:Zimbra/zm-mailbox.git      # If you have a GitHub Account
    git clone https://github.com/Zimbra/zm-mailbox.git  # Anonymous clone

Note: If you wish to contribute back to the project you will need to fork the repository and submit pull requests from your fork.

Once cloned locally you can proceed to setup the editor of your choice following one of the following processes.

# IntelliJ IDEA Community 2017.2

Zimbra Collaboration can be developed using many different IDEs or editors.
This document details how to setup IntelliJ IDEA Community edition (2017.2 as of this writing) to be used
to develop and debug a development Zimbra Collaboration.

## Creating a Project

1. Open IntelliJ IDEA CE.
1. Create a new empty project.

    ![alt text](./images/FileNewProject.png)
    ![alt text](./images/CreateProject.png)


1. Select location of new project. Recommend using '~/Projects/Zimbra'.

    ![alt text](./images/CreateProjectRoot.png)

1. 'Project Structure' will then appear:

    ![alt text](./images/EmptyProject.png)

    If it doesn't appear open it using the File menu:
    
    ![alt text](./images/ProjectStructure.png)


1. Add `native` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/NewModule.png)

    Push **Next**.

    Select the *native* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *native*.

    ![alt text](./images/NativeModule.png)

    Click **Finish**.

1. Add `common` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/NewModule.png)

    Push **Next**.

    Select the *common* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *common*.

    ![alt text](./images/CommonModule.png)

    Click **Finish**.

1. Add `soap` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/NewModule.png)

    Push **Next**.

    Select the *soap* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *soap*.

    ![alt text](./images/SoapModule.png)

    Click **Finish**.

1. Add `client` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/NewModule.png)

    Push **Next**.

    Select the *client* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *client*.


    ![alt text](./images/ClientModule.png)

    Click **Finish**.

1. Add `store` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/NewModule.png)

    Push **Next**.

    Select the *store* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *store*.

    ![alt text](./images/StoreModule.png)

    Click **Finish**.

1. Project Structure

    The Project structure should now look like the following:

    ![alt text](./images/FinalStructure.png)
