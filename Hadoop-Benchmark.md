# Setup Hadoop Benchmark

Here are my steps. First, checkout hadoop 2.10.0 binary, untar, and cd in to the hadoop directory.
```
wget http://apache.mirrors.hoobly.com/hadoop/common/hadoop-2.10.0/hadoop-2.10.0.tar.gz
tar xvf hadoop-2.10.0.tar.gz
cd hadoop-2.10.0
```

Modify the file `./etc/hadoop/core-site.xml`

```
<configuration>
    <property>
        <name>fs.seaweedfs.impl</name>
        <value>seaweed.hdfs.SeaweedFileSystem</value>
    </property>
    <property>
        <name>fs.defaultFS</name>
        <value>seaweedfs://localhost:8888</value>
    </property>
</configuration>
```

Then get the seaweedfs hadoop client jar.

```
cd share/hadoop/common/lib/
wget https://oss.sonatype.org/service/local/repositories/releases/content/com/github/chrislusf/seaweedfs-hadoop2-client/1.3.5/seaweedfs-hadoop2-client-1.3.5.jar
```

# TestDFSIO Benchmark

The TestDFSIO benchmark is used for measuring I/O (read/write) performance.

## TestDFSIO write tests
Start the TestDFSIO write tests:

```
bin/hadoop jar ./share/hadoop/mapreduce/hadoop-mapreduce-client-jobclient-2.10.0-tests.jar TestDFSIO -write -nrFiles 8 -fileSize 1GB -resFile /tmp/TestDFSIOwrite.txt

...
20/07/16 13:45:25 INFO fs.TestDFSIO: ----- TestDFSIO ----- : write
20/07/16 13:45:25 INFO fs.TestDFSIO:             Date & time: Thu Jul 16 13:45:25 PDT 2020
20/07/16 13:45:25 INFO fs.TestDFSIO:         Number of files: 8
20/07/16 13:45:25 INFO fs.TestDFSIO:  Total MBytes processed: 8192
20/07/16 13:45:25 INFO fs.TestDFSIO:       Throughput mb/sec: 37.96
20/07/16 13:45:25 INFO fs.TestDFSIO:  Average IO rate mb/sec: 38.03
20/07/16 13:45:25 INFO fs.TestDFSIO:   IO rate std deviation: 1.68
20/07/16 13:45:25 INFO fs.TestDFSIO:      Test exec time sec: 218.24
20/07/16 13:45:25 INFO fs.TestDFSIO:
```

## TestDFSIO read tests

Start the TestDFSIO read tests:

```
bin/hadoop jar ./share/hadoop/mapreduce/hadoop-mapreduce-client-jobclient-2.10.0-tests.jar TestDFSIO -read -nrFiles 8 -fileSize 1GB -resFile /tmp/TestDFSIOwrite.txt

...

20/07/16 13:46:57 INFO fs.TestDFSIO: ----- TestDFSIO ----- : read
20/07/16 13:46:57 INFO fs.TestDFSIO:             Date & time: Thu Jul 16 13:46:57 PDT 2020
20/07/16 13:46:57 INFO fs.TestDFSIO:         Number of files: 8
20/07/16 13:46:57 INFO fs.TestDFSIO:  Total MBytes processed: 8192
20/07/16 13:46:57 INFO fs.TestDFSIO:       Throughput mb/sec: 406.01
20/07/16 13:46:57 INFO fs.TestDFSIO:  Average IO rate mb/sec: 406.71
20/07/16 13:46:57 INFO fs.TestDFSIO:   IO rate std deviation: 16.61
20/07/16 13:46:57 INFO fs.TestDFSIO:      Test exec time sec: 21.68
20/07/16 13:46:57 INFO fs.TestDFSIO:
```