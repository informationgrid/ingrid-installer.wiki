Modifications in file "ANTINSTALL-CONFIG.XML"
-----------------------
1) Create a page with a choice between "Update" or "New"

        <target-select
            property      ="updateOrNew"
            displayText   ="Neuinstallation oder Update"
            defaultValue  ="true">
            <option value="setUpdateProperty" text="Update (Einstellungen bleiben erhalten)"/>
            <option value="setInstallProperty" text="Neuinstallation"/>
        </target-select>

2) Create a page, which is only shown on update. Input of the existing target directory.
   
Important attributes for this page are:

        target               ="patchFiles"
        postDisplayTarget    ="antinstaller-determineVersion"

The target "antinstaller-determineVersion" is offered by the installer and extracts the version of the component to be updated.

    <page
            ifTarget    ="setUpdateProperty"
            type        ="input"
            name        ="properties"
            displayText ="Benötigte Installationsoptionen"
            target      ="patchFiles"
            postDisplayTarget = "antinstaller-determineVersion">
        <directory
            property            ="installDir"
            defaultValue        ="/opt/ingrid/${project.artifactId}-${project.version}"
            defaultValueWin     ="${env.ProgramFiles}\${project.artifactId}-${project.version}"
            displayText         ="Altes Installationsverzeichnis"
            create              ="false"
            checkExists         ="true" />
    </page>

3) All other pages must be shown when installation is set to "New". So the following attribute has to be set:

    ifTarget    ="setInstallProperty"

Modifications in file "BUILD.XML"
-----------
4) Define the following properties:

        <!-- THESE PORPERTIES ARE NECESSARY FOR UPDATES -->
        <property name="libraryDir"         value="lib" />
        <property name="libraryIdent"       value="ingrid-iplug-csw-dsc-" />
        <!-- <property name="libraryIdent"       value="MANIFEST.MF" /> -->
        <property name="versionsWithConfigurations"  value="" />
        <property name="minSupportedVersion" value="3.2.0" />

**libraryDir**: shows the directory where the jar or property file is
**libraryIdent**: defines the name of the library which contains the MANIFEST-file or the file itselfs
**versionsWithConfigurations**: contains those versions, which need extra configuration (this must not be done for all unconfigured patches)
**minSupportedVersion**: since which version, is the update process supported (in that project)

4) Set the basedir as an attribute of the project:

        basedir="."

5) Import the external build-Scripts:

        <import file="build-installer-utils.xml"  as="utils" />
        <import file="build-patch.xml"            as="patch" />

The first lib contains useful functions and the latter will be used for specific patch-calls for this component. 

6) Changes for the installation:

        <target name="setUpdateProperty" depends="checkPreconditionsForUpdate, extractUpdate">
            <property name="installType" value="update" />
            <property name="updateProcedure" value="true" />
        </target>
        
        <target name="setInstallProperty" depends="extract">
            <property name="installProcedure" value="true" />
        </target>

It's important that no configuration files are overwritten during the update/extraction. The best way is to over an user defined property file, which contains all the settings.
The target "checkPreconditionsForUpdate" checks, if all preconditions are valid. If not the installation will fail!

7) The target "extractUpdate" (Example):

        <target name="extractUpdate">
            <unzip src="${antinstaller.jar}" dest=".">
                <patternset>
                    <include name="**/*.*"/>
                    <exclude name="${componentName}/webapp/WEB-INF/configuration.xml" />
                </patternset>
            </unzip>
            
            <delete>
                <fileset dir="${installDir}/lib" includes="**/*"/>
            </delete>
            
            <move toDir="${installDir}">
                <fileset dir="./${componentName}"/>
            </move>
        </target>

First, the component will be extracted into a temporary directory. All files that have been modified on a previous installation must not be overwritten! Afterwards the lib-directory will be removed to prevent conflicts with new libraries. At last the extracted component will be moved to the previous installation directory.

The "BUILD-PATCH.XML"-file
-----------------
8)  Add target to build-patch.xml:

    <project name="<component-name> Patches">
        <target name="patchFiles" depends="">
            <!-- patch order determined through depends-order -->
        </target>
    </project>

The depends-attribute contains all the target with the patches to execute. The order is important and must be chronological. Every patch check itself if it must be executed, depending on the determined previous version of the component.

9) Add a Patch-Target if needed:

        <target name="patchFromVersion3.2.1.1">
            <compareVersion value1="${oldVersion}" value2="3.2.1.1" prop="compResult"/>
            <if>
                <not>
                    <equals arg1="${compResult}" arg2="1" />
                </not>
                <then>
                    <echo>Patching spring.xml file in basedir: </echo>
                    <patchFile patchFile="patches/3.3.0/spring.xml.patch" originalFile="${installDir}/webapp/WEB-INF/spring.xml" />
                </then>
            </if>
        </target>

The patches should be put within the ant-installer-directory according to the following structure:

        ant-installer
        |--patches
           |--3.2.0
              |--spring.xml.patch
           |--3.2.1
              |--spring.xml.patch
           |--3.3.0
              |--communication.xml.patch
