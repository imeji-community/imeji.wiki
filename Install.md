## Download imeji

The latest stable version of imeji is always available at this location: 

  1. [Download imeji](http://rd.mpdl.mpg.de/nexus/content/groups/public/org/imeji/imeji/) : choose the latest version, and click on the war file (imeji.war)
  2. Rename the file imeji.war
  3. If you are only upgrading to a newer version of imeji, please follow the [migration instructions](/install/migration/)
If you are looking for detailed information about releases (including upcoming) please refer to the [Release History](https://github.com/imeji-community/imeji/wiki/Software-releases). You should [set up a server](https://github.com/imeji-community/imeji/wiki/Server-setup) at this point, if you have not already.  

## Install imeji

  1. Copy the imeji war file to your server: 
    * Tomcat: Tomcat_home/webapps
  2. Create, and edit the properties files (as defined here: [imeji properties](/?page_id=266))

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