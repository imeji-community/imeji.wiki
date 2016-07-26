## Operating system

As a Java software, imeji works on all operating system where Java is installed. Nevertheless, we recommend using <http://www.opensuse.org> (or SUSE Linux Enterprise Server) which is used for the development and testing of imeji. 

## Install Java Development Kit

imeji supports Java 8, to set it up: 

  * [Download Java Development Kit 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
  * [Set JAVA_OPTS](https://github.com/imeji-community/imeji/wiki/Server-setup#Java_Virtual_Machine_settings)

_Notes: _
     * _Java 6 is not supported anymore from imeji 2.0.0.0 version, Java 7 is not supported anymore from imeji 3.4.0.0 version._
     * _We have a report that [OpenJDK](http://openjdk.java.net/) seems to be working just fine as well, see the [installation instructions](http://openjdk.java.net/install/) and follow the instructions for JDK8._

## Install Tomcat

imeji runs with Tomcat 7.x: 

  * [Download Tomcat](http://tomcat.apache.org/download-70.cgi)

## (Optional) Install Elasticsearch

imeji uses Elasticsearch to power its search. Even though Imeji can be installed standalone (it will start its own Elasticsearch node), we strongly recommend to install an Elasticsearch cluster separately for productive use. 

  1. [Download Elasticsearch 2.0.1](https://www.elastic.co/downloads/past-releases/elasticsearch-2-0-1)
  2. Unpack it on your Elasticsearch server
  3. Edit _/elasticsearch_home/config/elasticsearch.yml_: Set property _cluster.name_: yourcluster same as in imeji.properties _elastic.cluster.name_
  4. (if Elasticsearch is installed separately): [install ICU Analysis plugin](https://www.elastic.co/guide/en/elasticsearch/plugins/current/analysis-icu.html)
  5. Start Elasticsearch with: _/elasticsearch_home/bin/elasticsearch -d_ (-d: to run process as daemon)

### Installation snippet

Example for installing elasticsearch 2.0.1. Please, adapt it to your installation 
    
    
    wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.0.1/elasticsearch-2.0.1.tar.gz
    tar xfvz elasticsearch-2.0.1.tar.gz
    mv elasticsearch-2.0.1 /data/
    cd /data 
    useradd elastic 
    chown -R elastic: elasticsearch-2.0.1/ 
    export ES_HEAP_SIZE="2g" 
    su elastic 
    cd elasticsearch-2.0.1/config/ 
    vi elasticsearch.yml // Edit the file as you need 
    /data/elasticsearch-2.0.1/bin/plugin install analysis-icu 
    /data/elasticsearch-2.0.1/bin/elasticsearch -d

We recommend following configurations in imeji.properties: 
* if imeji is running standalone (i.e. without separate Elasticsearch cluster):
<pre>
   elastic.cluster.name= clustername
   elastic.cluster.local=true
   elastic.cluster.data=true
   elastic.cluster.home= /data/imeji/elastic
   elastic.analyser = standard
</pre>
* (**strongly recommended**) if you installed your own Elasticsearch cluster
<pre>    
   elastic.cluster.name= clustername
   elastic.cluster.local=false
   elastic.cluster.data=false
   elastic.cluster.home= /data/imeji/elastic
   # If ICU Analysis plugin is installed
   elastic.analyser = ducet_sort
<pre>


For better performance, Elasticsearch cluster might be installed on a separate server than imeji server. 

## (Optional) Install Apache Server

For special http settings, such as changing the default port configuration, URL customization or https settings, you may want to download and install the [Apache HTTP server](http://httpd.apache.org/). Recommended configuration: 
    
    
    # Add following lines at the end of your proxypass rules. Change the port, if needed.
    ProxyPass /imeji http://localhost:8080/imeji
    ProxyPassReverse /imeji http://localhost:8080/imeji
    ProxyPass / http://localhost:8080/imeji
    ProxyPassReverse / http://localhost:8080/imeji

  * Important: following modules must be loaded in Apache Server 
    * proxy_module
    * proxy_http_module

## (Optional) Install ImageMagick

imeji uses <http://www.imagemagick.org/> (from imeji version 1.3.0.0) to support more various formats e.g. images, videos and audio formats. Therefore we strongly recommend to install it: 

  * Follow the installation instructions according to your operating system
  * Set the ImageMagick properties in [imeji.properties](/?page_id=266)

## (Optional) CoNE service - install your own or use existing CoNE service

The Max Planck Digital Library (MPDL)  provides a [Control of Named Entities Service](http://pubman.mpdl.mpg.de/cone/),  which is a home to several controlled vocabularies, publicly available for reuse. You may use these vocabularies during the definition of your metadata fields. During item editing, values will be autosuggested from the selected vocabulary and selected value will be set as a metadata value. To **install your own CoNE service** on your server, see <http://colab.mpdl.mpg.de/mediawiki/CoNE:Installation> To **use the existing MPDL CoNE service** edit the following property files as follows: 

  * In [imeji.properties](/?page_id=266) :
<pre>
   cone.isos639_1.all=http://pubman.mpdl.mpg.de/cone/iso639-1/all
</pre>

  * all properties in [vocabularies.properties](/install/properties/) (according to what you need, an example for the MPDL CoNE service provided below)

<pre>
cone_authors=http://pubman.mpdl.mpg.de/cone/persons/query?format=json&n=10&m=full&q=
cone_CreativeCommons_licenses=http://api.creativecommons.org/rest/1.5/simple/chooser?locale=
cone_journals=http://pubman.mpdl.mpg.de/cone/journals/query?format=json&n=10&m=full&q=` `cone_Languages_(iso639-3)=http://pubman.mpdl.mpg.de/cone/iso639-3/query?format=json&n=10&m=full&q=
cone_IANA_Mimetypes=http://pubman.mpdl.mpg.de/cone/mimetypes/query?format=json&n=10&m=full&q=
cone_DDC_Subjects=http://pubman.mpdl.mpg.de/cone/mpipks/query?format=json&n=10&m=full&q=
google_geo_api=https://maps.googleapis.com/maps/api/geocode/json?sensor=false&address=
</pre>
To use other existing CoNE service installation, just change the base URL (i.e. `http://pubman.mpdl.mpg.de/cone` to the appropriate value of the CoNE service) 

## (Optional) Digilib

If you want to use Digilib (from imeji version 1.3.0.0), follow the installation at the [imeji Digilib page](/?page_id=34). 

## Performance tuning

### Hardware

  * imeji performance is widely influenced (more than any other hardware component) by the amount of RAM installed. The minimum needed is 3 GB, but we recommend 16 GB for good scalability and a 64-bits system.

### Java Virtual Machine settings

  * with 16 GB RAM and more: -Xms4096m -Xmx4096m -XX:MaxPermSize=512m -Djava.awt.headless=true
  * with 8 GB RAM : -Xms2048m -Xmx2048m -XX:MaxPermSize=256m -Djava.awt.headless=true
  * with 4 GB RAM : -Xms1024m -Xmx1024m -XX:MaxPermSize=256m -Djava.awt.headless=true
You can specify these parameters in: 
  * JAVA_OPTS, or
  * CATALINA_OPTS (if using Tomcat), or
  * in setenv.sh (if using Tomcat) (recommended)

### Page Compression

* We recommend to enable compression of html pages.This can be done via:
   * Tomcat: edit the server.xml file with:

<pre>
<Connector URIEncoding="UTF-8" connectionTimeout="20000" port="8080" 
           protocol="HTTP/1.1" redirectPort="8443"
           compression="on" 
           compressableMimeType="text/html,text/xml,text/plain,text/css,application/x-javascript,application/xml,application/javascript,application/json,application/xhtml+xml"/>
</pre>

   *Apache: http://httpd.apache.org/docs/2.0/mod/mod_deflate.html