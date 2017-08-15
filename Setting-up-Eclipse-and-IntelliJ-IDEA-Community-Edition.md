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

![alt text](./images/CreateProject.png)
