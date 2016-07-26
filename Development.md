### Install Java

imeji supports java 8. Compatibility with Java 7 or previous versions is not guaranteed: 

  * [Download Java](http://java.com/en/download/)

### Install Eclipse

For the development, we encourage to use the Eclipse IDE for JEE developers: 

  * [Download Eclipse](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/junosr1)

### Install Maven

imeji uses Maven: 

  * [Download Maven](http://maven.apache.org/download.html)
To install Maven, please follow [ this guide](http://colab.mpdl.mpg.de/mediawiki/Installation_of_maven). You can also use the Maven Eclipse plugin. To install it, please check the [M2Eclipse](http://www.eclipse.org/m2e/) pages. 

### Install Application Server

imeji needs an application server to run. Currently it supports  **_Tomcat_ **and **_JBoss _**application servers. 

### Tomcat

  * [Download Tomcat 7](http://tomcat.apache.org/download-70.cgi)

#### Import Tomcat in Eclipse

  1. Open Eclipse
  2. On the top menu, select _Window -> Show View -> Server_ (If server is not displayed, select Other and then Server)
  3. Right click in the Server View, select _New -> Server_
  4. Select _Apache -> Tomcat v7.0_ and click _Finish_ (or _Next_ if you want to change the default ports)

#### Configuration

  * Edit _web.xml_ connectors with URIEncoding attribute, as following:
` <Connector URIEncoding="UTF-8"/>`  

### JBoss

  * [Download JBoss 7.1.1](http://www.jboss.org/jbossas/downloads/)

#### Import JBoss in Eclipse

  1. Open Eclipse
  2. Since Jboss 7 is not in last default Eclipse, you need to import the Jboss plugin: On the top menu, select _Help -> Eclipse Marketplace_. Search for Jboss. Install either JBoss Tools or JBoss developer studio.
  3. On the top menu, select _Window -> Show View -> Server_ (If Server is not displayed, select Other and then Server)
  4. Right click in Server View, select _New -> Server_
  5. Select _JBoss -> JBoss 7_ and click finish (or next if you want to change the default ports)

#### Config

  * Edit _standalone.xml_ with (after the extensions):
    
    
       <system-properties>
           <property name="org.apache.catalina.connector.URI_ENCODING" value="UTF-8"/>
           <property name="org.apache.catalina.connector.USE_BODY_ENCODING_FOR_QUERY_STRING" value="true"/>
       </system-properties>

### Download imeji sources

The imeji code source is hosted at [Github](https://github.com/imeji-community/imeji). We recommend to use the official Github client: 

  * [Download Github client for Windows](http://windows.github.com/)
  * [Download Github client for Mac](http://mac.github.com/)
  * [Download Github client for Eclipse](http://eclipse.github.com/)

#### Clone imeji on Windows

After having installed the Github client for Windows, go on [imeji Github page](https://github.com/imeji-community/imeji) and click on "clone in Windows". 

### Import imeji in Eclipse

  1. Open Eclipse
  2. Click on top menu "File"
  3. Select Import
  4. Select Maven: Existing Maven Project and click on next
  5. Browse file system, select the imeji directory and click _Finish_

### Install jRebel

jRebel is tool enabling automatic "hot deploy" to avoid to redeploy of your application on the server for each change. It can be downloaded [here](http://zeroturnaround.com/software/jrebel/download/prev-releases/). To install it: 

  1. Unzip jRebel, and copy it somewhere in your computer
  2. Add the license file in the jrebel_home directory (see also the note below)
  3. Add it to your server (Server -> double click on Server -> Open launch configuration -> Arguments) (replace JREBEL_HOME_PATH with your local path): 
    1. for Tomcat: <pre>-javaagent:JREBEL_HOME_PATHjrebel.jar</pre>
    2. for JBoss: <pre>-noverify -javaagent:JREBEL_HOME_PATHjrebel.jar</pre>
  4. Check: that server _Publishing_ is set on _Never publish automatically_ and that imeji is build automatically (top menu  _Project -> Build automatically_)
_**Note**: jRebel is free for open source development. Ask for a license at <http://zeroturnaround.com/>._

### Compile imeji

  * Make sure property files are in place: 
    * Tomcat: TOMCAT_HOME/conf
    * JBoss: JBOSS_HOME/standalone/configuration
  * Compile imeji with

<pre>mvn clean install</pre>

  * Deploy the files 
    * For Tomcat users: Copy generated _imeji.war_ file in the _TOMCAT_HOME/webapps_
    * For JBoss users: Compile ear: clean install jboss-as:deploy (use then jboss-as:redeploy)
  * Start your application server (follow the application server specific instructions)
  * imeji is available at <http://localhost:8080/imeji/> (the port :8080 depends on your configuration, Apache server can be used to hide the port in the url)
  * If you want to use the [ Fledged Data Service](http://colab.mpdl.mpg.de/mediawiki/ESciDoc_Services_FledgedDataService) you need to adapt the fds.properties

### Install imeji under Arch Linux

A manual can be found [here](https://github.com/imeji-community/imeji/wiki/Install-imeji-under-Arch-Linux).