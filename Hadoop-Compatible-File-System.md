# Hadoop Compatible File System

# Test SeaweedFS on Hadoop

Suppose you are getting a new Hadoop installation. Here are the minimum steps to get SeaweedFS to run.

You would need to start a weed filer first, download the seaweedfs-hadoop-client-xxx.jar, and do the following:

```
$ cd ${HADOOP_HOME}
$ echo "<configuration></configuration>" > etc/hadoop/mapred-site.xml
$ bin/hdfs dfs -Dfs.defaultFS=seaweedfs://localhost:8888 \
               -Dfs.seaweedfs.impl=seaweed.hdfs.SeaweedFileSystem \
               -libjars ./seaweedfs-hadoop-client-1.0-SNAPSHOT.jar \
               -ls /

```