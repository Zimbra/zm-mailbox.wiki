# Work In-Progress

# IntelliJ IDEA Community 2017.2

Zimbra Collaboration can be developed using many different IDEs or editors.
This document details how to setup IntelliJ IDEA Community edition (2017.2 as of this writing) to be used
to develop and debug a development Zimbra Collaboration.

Clone the zm-zcs repository:

    git clone git@github.com:Zimbra/zm-zcs.git

Create `eclipse-ivysettings.xml` inside `zm-zcs` to hold the Ivy settings.

*Note*: You will have to update the path to match your directory structure. Replace *\<username\>* with your username. If you are running on Mac OS X update the path prefix accordingly. The path **_MUST_** be absolute.

    <ivysettings>
     <settings defaultResolver="chain-resolver" />
     <property name="archiva-internal"
         value="http://zdev-vm007.eng.zimbra.com:8080/repository/internal" />
     <resolvers>
       <chain name="chain-resolver" returnFirst="true">
         <filesystem name="local">
           <!-- zm*** jar files that have not been published to internal Archiva repo or public maven repo live in ~/.zcs-deps/zimbra/ -->
           <artifact pattern= "/home/<username>/.zcs-deps/[organisation]/[module]/[module]-[revision].[ext]" />
           <!-- TODO: the next 2 patterns should be removed once all zm-*** repos produce versioned artifacts and publish them to local repo -->
           <artifact pattern= "/home/<username>/.zcs-deps/[organisation]-[revision].[ext]" />
           <artifact pattern= "/home/<username>/.zcs-deps/[organisation].[ext]" />
         </filesystem>
         <ibiblio name="zimbra-internal" m2compatible="true" usepoms="false" root="${archiva-internal}" />
         <ibiblio name="maven" m2compatible="true" usepoms="false"/>
       </chain>
     </resolvers>
    </ivysettings>

Clone the zm-mailbox repository:

    git clone git@github.com:Zimbra/zm-mailbox.git
    git clone https://github.com/Zimbra/zm-mailbox.git

Once cloned locally you can proceed to setup a IntelliJ IDEA project.

## Creating a Project

1. Open IntelliJ IDEA CE.
1. Create a new empty project.

    ![alt text](./images/FileNewProject.png)
    ![alt text](./images/CreateProject.png)


1. Select location of new project. Recommend using 'zm-mailbox' and placing in the root of the previous checkout.

    ![alt text](./images/CreateProjectMailbox.png)

1. Show the Project Structure:

    ![alt text](./images/ProjectStructure.png)
    ![alt text](./images/EmptyProject.png)

1. Add `native` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/ModuleNext.png)

    Push **Next**.

    Select the *native* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *native*.

    ![alt text](./images/NativeModule.png)

    Click **Finish**.

1. Add `common` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/ModuleNext.png)

    Push **Next**.

    Select the *common* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *common*.

    ![alt text](./images/CommonModule.png)

    Click **Finish**.

1. Add `soap` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/ModuleNext.png)

    Push **Next**.

    Select the *soap* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *soap*.

    ![alt text](./images/SoapModule.png)

    Click **Finish**.

1. Add `client` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/ModuleNext.png)

    Push **Next**.

    Select the *client* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *client*.


    ![alt text](./images/ClientModule.png)

    Click **Finish**.

1. Add `store` as a **new** module.

    ![alt text](./images/AddModule.png)
    ![alt text](./images/ModuleNext.png)

    Push **Next**.

    Select the *store* directory underneath the project root using the **Content root** selector.
    This will change all of the names to *store*.

    ![alt text](./images/StoreModule.png)

    Click **Finish**.

1. Project Structure

    The Project structure should now look like the following:

    ![alt text](./images/FinalStructure.png)
