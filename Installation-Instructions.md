![Hi-WAY Logo](https://www2.informatik.hu-berlin.de/~buxmarcn/images/logo_hiway.png)

### Prerequisites
* Hadoop 2.x
* Java 1.7 or higher

### Three-Step Installation
On all Hadoop worker nodes:
* **Install Hi-WAY**: Clone and build manually (against your installed Hadoop version), or download the latest build from [Sonatype](https://oss.sonatype.org/#nexus-search;quick~hiway-dist).
* **Make Hi-WAY available to YARN Containers**: Add the Hi-WAY folder and the lib folder within it to the yarn.application.classpath property in the yarn-site.xml configuration file.
* **Configure Hi-WAY**: Generate the hiway-site.xml as found in the [hiway-chef repository](https://github.com/marcbux/hiway-chef/blob/master/templates/default/hadoop.hiway-site.xml.erb) and put it into the $HADOOP_CONF_DIR.