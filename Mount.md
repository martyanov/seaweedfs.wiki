### Supported Features
With "weed mount", the files can be operated as a local file. The following operations are supported.
* file read / write
* create new file
* mkdir
* list
* remove
* rename
* chmod
* chown
* soft link
* display free disk space

// planned
* hard link


### Mount as FUSE

This uses bazil.org/fuse, which enables writing FUSE file systems on Linux and OS X. On OS X, it requires OSXFUSE (http://osxfuse.github.com/).

```bash
# assuming you already started weed master, weed volume and filer
weed mount -filer=localhost:8888 -dir=/some/existing/dir -filer.path=/one/remote/folder
weed mount -filer=localhost:8888 -dir=/some/existing/dir -filer.path=/
# example: mount one collection and a folder to a local directory
weed mount -filer=localhost:8888 -dir=~/folder_on_seaweedfs -filer.path=/home/chris -collection=chris
```

Now you can operate the SeaweedFS files, browsing or modifying directories and files, in local file system. 
To unmount, just shut it down the "weed mount".

### Weed Mount Architecture

"weed mount" has a persistent client connecting to Master, to get the location updates of all volumes.
There are no network round trip to lookup the volume id location.

For reads:
1. Client Reads File Metadata => Weed Filer => Weed Filer database (LevelDB, Cassandra, Redis, Mysql, Postgres, etc)
2. Client Reads File Chunks => Weed Volume Servers

![](MountRead.png)

For writes:
1. Client uploads data to Weed Volume Servers, and breaks the large files into chunks.
2. Client writes the metadata and chunk information into Filer and then into Filer database.

![](MountWrite.png)

### Weed Mount Performance Benchmark

"sysbench" is used here. If you have better benchmarking tools, please share your results.

```
$ brew install sysbench
$ cd /a/mounted/folder
$ sysbench --test=fileio --file-total-size=1G prepare

$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=300 --max-requests=0 --num-threads=1 run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.15 (using bundled LuaJIT 2.1.0-beta2)

Running the test with following options:
Number of threads: 1
Initializing random number generator from current time


Extra file open flags: (none)
128 files, 8MiB each
1GiB total file size
Block size 16KiB
Number of IO requests: 0
Read/Write ratio for combined random IO test: 1.50
Periodic FSYNC enabled, calling fsync() each 100 requests.
Calling fsync() at the end of test, Enabled.
Using synchronous I/O mode
Doing random r/w test
Initializing worker threads...

Threads started!


File operations:
    reads/s:                      294.83
    writes/s:                     196.56
    fsyncs/s:                     629.32

Throughput:
    read, MiB/s:                  4.61
    written, MiB/s:               3.07

General statistics:
    total time:                          300.0058s
    total number of events:              336092

Latency (ms):
         min:                                    0.00
         avg:                                    0.89
         max:                                   33.51
         95th percentile:                        4.41
         sum:                               299423.69

Threads fairness:
    events (avg/stddev):           336092.0000/0.00
    execution time (avg/stddev):   299.4237/0.00

```
The above is single-threaded. The following uses 32 threads.
```
$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=300 --max-requests=0 --num-threads=32 run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --num-threads is deprecated, use --threads instead
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.15 (using bundled LuaJIT 2.1.0-beta2)

Running the test with following options:
Number of threads: 32
Initializing random number generator from current time


Extra file open flags: (none)
128 files, 8MiB each
1GiB total file size
Block size 16KiB
Number of IO requests: 0
Read/Write ratio for combined random IO test: 1.50
Periodic FSYNC enabled, calling fsync() each 100 requests.
Calling fsync() at the end of test, Enabled.
Using synchronous I/O mode
Doing random r/w test
Initializing worker threads...

Threads started!


File operations:
    reads/s:                      4914.00
    writes/s:                     3276.05
    fsyncs/s:                     10496.74

Throughput:
    read, MiB/s:                  76.78
    written, MiB/s:               51.19

General statistics:
    total time:                          300.0264s
    total number of events:              5602458

Latency (ms):
         min:                                    0.00
         avg:                                    1.71
         max:                                  229.09
         95th percentile:                        7.30
         sum:                              9588103.39

Threads fairness:
    events (avg/stddev):           175076.8125/894.73
    execution time (avg/stddev):   299.6282/0.00



```