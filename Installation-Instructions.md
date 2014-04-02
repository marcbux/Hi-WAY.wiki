### Prerequisites
* Hadoop 2.2.0 with $HADOOP_HOME/bin added to $PATH on all worker nodes
* Java 1.7 as the default JRE in $HADOOP_CONF/DIR/hadoop_env.sh

### Installation
* Install Hi-WAY library
<br> `wget https://github.com/marcbux/Hi-WAY/raw/master/bin/hiway.jar -P $HADOOP_HOME/share/hadoop/yarn/lib`
* Install Cuneiform library
<br> `wget https://github.com/joergen7/cuneiform/raw/master/cuneiform-0.14.03.6.jar -P $HADOOP_HOME/share/hadoop/yarn/lib`
* Install Pegasus libraries (if DAX workflows are to be executed):
<br> `wget http://download.pegasus.isi.edu/wms/download/4.2/pegasus-binary-4.2.2-x86_64_deb_6.tar.gz`
<br> `tar xzvf pegasus-binary-4.2.2-x86_64_deb_6.tar.gz`
<br> `cp pegasus-4.2.2/share/pegasus/java/*.jar $HADOOP_HOME/share/hadoop/yarn/lib/`

### Run an Example
* Obtain Cuneiform example
<br> `wget https://github.com/joergen7/cuneiform/raw/master/variant-call07a.cf`
* Run the example from command line
<br> `yarn jar software/hadoop-2.2.0/share/hadoop/yarn/lib/hiway.jar -jar software/hadoop-2.2.0/share/hadoop/yarn/lib/hiway.jar de.huberlin.hiway.app.Client -workflow variant-call07a.cf`

### Notes
* Note that Hadoop as well as Hi-WAY can be installed without any root privileges whatsoever