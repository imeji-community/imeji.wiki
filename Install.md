## Download imeji

The latest stable version of imeji is always available at this location: 

  1. [Download imeji](http://rd.mpdl.mpg.de/nexus/content/groups/public/org/imeji/imeji/) : choose the latest version, and click on the war file (imeji.war)
  2. Rename the file imeji.war
  3. If you are only upgrading to a newer version of imeji, please follow the [migration instructions](https://github.com/imeji-community/imeji/wiki/Migration)
If you are looking for detailed information about releases (including upcoming) please refer to the [Release History](https://github.com/imeji-community/imeji/wiki/Software-releases). You should [set up a server](https://github.com/imeji-community/imeji/wiki/Server-setup) at this point, if you have not already.  

## Install imeji

  1. Copy the imeji war file to your server: 
    * Tomcat: Tomcat_home/webapps
  2. Create, and edit the properties files (see below)

## Properties

The property files must be edited and put in the right folder to install imeji. Currently, there are two properties files:

 1. Check the [imeji.properties](https://github.com/imeji-community/imeji/blob/develop/src/main/resources/imeji.properties) and adapt them to your environment
 2. Download [vocabulary.properties](http://demo.imeji.org/imeji/file/vocabulary.properties?id=http%3A//demo.imeji.org/imeji/file/1PnoNfALMfDJ5vjB/eb/2e/2f/15-9f8d-4bc8-adbe-51e3d042d359/0/original/706764c2c0c1fd0cb2fa88c414c9392b.properties&download=1) (To be installed with [CoNE: Service for Control of Named Entities](http://colab.mpdl.mpg.de/mediawiki/Service_for_Control_of_Named_Entities))

Save  both files in:
* For JBoss 7: jboss_home/standalone/configuration/
* For Tomcat 7: tomcat_home/conf



## Start imeji

  1. run 
    * Tomcat: Tomcat_home/bin/startup.xx
  2. imeji runs under your_server:port/imeji
_Note_: Before a start, it is recommended to clean the work and temp directories. 

> First time start: the administrator account _admin@imeji.org_  is created automatically during the first start of your imeji instance. The password is: _admin_. **PLEASE, CHANGE THE PASSWORD IMMEDIATELY!**

## Stop imeji

  1. Run 
    * Tomcat: Tomcat_home/bin/shutdown.xx
  2. (Linux) Check with ps aux| grep java whether Tomcat has been really stopped. If not, kill it! (If tomcat is not stopped, you won't be able to start it...)