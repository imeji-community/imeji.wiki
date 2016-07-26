
## Offline backup and restore

### Backup of data

The offline imeji backup ist most complete and should be performed on a non-running imeji instance. This procedure will describe only the backup of imeji data (not the Elasticsearch) 

  1. Stop imeji application server (see [Install: Stop imeji](https://github.com/imeji-community/imeji/wiki/Install#stop-imeji))
  2. Copy all files from directories specified in [imeji.properties](https://github.com/imeji-community/imeji/wiki/Install#properties) for 'imeji.tdb.path' (Jena TDB data) and 'imeji.storage.path' (actual uploaded files) to your backup location (tar, zip data in the backup location if preferred)
  3. Start imeji application server (see [Install: Start imeji](https://github.com/imeji-community/imeji/wiki/Install#start-imeji))
We also provide a **bash script** which you may adapt to your needs schedule its execution as preferred. Check our [sources on GitHub](https://github.com/imeji-community/imeji/blob/develop/src/main/resources/scripts/imeji.sh). 

> Note: sole backup of the files specified in the 'imeji.storage.path' directory you may perform at any time and there is no need to stop your running imeji instance.

### Restore of data

  1. Stop imeji application server (see [Install: Stop imeji](https://github.com/imeji-community/imeji/wiki/Install#stop-imeji))
  2. Restore files from your backup location to desired new data location 
    * if you restore to the previous locations specified in [imeji.properties](https://github.com/imeji-community/imeji/wiki/Install#Properties/) 'imeji.tdb.path' (Jena TDB data) and 'imeji.storage.path' (actual uploaded files) make sure they are empty before restoring
    * if your backup has been archived with tar or zip make sure data is properly extracted
  3. Check if directories specified in 'imeji.tdb.path' and 'imeji.storage.path' have correct values and point to the locations from step 2
  4. Start the imeji application server (see [Install: Start imeji](https://github.com/imeji-community/imeji/wiki/Install#start-imeji))
  5. Log in as administrator user (e.g. admin@imeji.org) and reindex the data again by invoking _Admin->Storage administration->Tools->Search->Re-index_

### Backup/restore of application server (Tomcat example)

To **backup the application server** where imeji runs at best follow the official documentation for the application server. Additionally, make sure you backup your configuration data and [properties](https://github.com/imeji-community/imeji/wiki/Install#Properties/). Below a very simplified example for Tomcat, procedure may differ depending on your specific installation. Backup i.e. copy to desired backup location all data available in _tomcat_home_ directory. You may exclude following directories: 

  * tomcat_home/work
  * tomcat_home/temp
  * tomcat_home/webapps/imeji
  * tomcat_home/logs

> Note:  _tomcat_home/webapps/imeji_ is a directory and it is not necessary to backup, as it is automatically restored during deployment or the application server startup. Do not confuse this with the _imeji.war_ file which is in _/tomcat_home/webapps_ directory - imeji.war file should be preserved.

To **restore the Tomcat application server** copy the backup to a desired location, remove data from /work and /temp directories and [start the imeji instance](https://github.com/imeji-community/imeji/wiki/Install#start-imeji). If you had any other specific settings elsewhere which points to the _tomcat_home_ and if you changed the _tomcat_home_, make sure you change those settings accordingly.  

## Hot backup and restore

> TODO

## Elasticsearch cluster backup and restore

Please refer to the official documentation: 

  * [Elastic search documentation to backup your data](https://www.elastic.co/guide/en/elasticsearch/reference/current/backup.html) (useful when upgrading to newer version)
  * [Elasticsearch documentation to backup your cluster](https://www.elastic.co/guide/en/elasticsearch/guide/current/backing-up-your-cluster.html) (useful for complete disaster recovery scenario)
  * [Restoring data from a snapshot](https://www.elastic.co/guide/en/elasticsearch/guide/current/_restoring_from_a_snapshot.html)