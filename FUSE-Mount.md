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
* hard link
* display free disk space

### Mount as FUSE

This uses seaweedfs/fuse, which enables writing FUSE file systems on Linux and OS X. On OS X, it requires OSXFUSE (http://osxfuse.github.com/).

```bash
# assuming you already started weed master, weed volume and filer
weed mount -filer=localhost:8888 -dir=/some/existing/dir -filer.path=/one/remote/folder
weed mount -filer=localhost:8888 -dir=/some/existing/dir -filer.path=/
# example: mount one collection and a folder to a local directory
weed mount -filer=localhost:8888 -dir=~/folder_on_seaweedfs -filer.path=/home/chris -collection=chris
```

Now you can operate the SeaweedFS files, browsing or modifying directories and files, in local file system. 
To unmount, just shut it down the "weed mount".

#### Mount outside of a SeaweedFS cluster

Besides connecting to filer server, `weed mount` also directly connects to volume servers directly for better performance. However, if the SeaweedFS cluster is started by Kubernetes or docker-compose, the volume servers only knows its own IP addresses inside the cluster, which are not accessible by `weed mount`.

`weed mount -outsideContainerClusterMode` option can help here. It assumes:
  * All volume server containers are accessible through the same hostname or IP address as the filer.
  * All volume server container ports are open external to the cluster.

So the `weed mount -outsideContainerClusterMode -filer=<filerHostname:filerPort>` will use the filer server's hostname to replace volume servers' hostname, but keeping the volume servers' port number unchanged.

### Weed Mount Architecture

`weed mount` has a persistent client connecting to Master, to get the location updates of all volumes.
There are no network round trip to lookup the volume id location.

For reads:
1. Client Reads File Metadata => Weed Filer => Weed Filer database (LevelDB, Cassandra, Redis, Mysql, Postgres, etc)
2. Client Reads File Chunks => Weed Volume Servers

![](MountRead.png)

For writes:
1. Client uploads data to Weed Volume Servers, and breaks the large files into chunks.
2. Client writes the metadata and chunk information into Filer and then into Filer database.

![](MountWrite.png)

### Weed Mount Performance

Compared to any other distributed file systems, the `weed mount` performance should exceed most other solutions, or at least on par. This is because `weed mount` has multiple optimization techniques:
* asynchronously replicate the metadata updates to local db. There are no remote metadata read operations at all.
* cached most recently accessed data. 
* batch small writes into large writes.

Due to the limitation of FUSE and network IO, the performance of the mounted file system is expected to be less than local disk. `weed mount` still needs to write to remote filer server and volume servers to ensure data persistence.

So if your data is temporary local files, try to move the writes to other unmounted directories. If the data is shared across the distributed file system, the additional cost to write should be acceptable for most cases.

For example, you can create a soft link to a directory or a file on a local disk, and put temp data there.

#### Benchmark Results

"sysbench" is used here. If you have better benchmarking tools, please share your results.

```
$ brew install sysbench
$ cd /a/mounted/folder
$ sysbench --test=fileio --file-total-size=1G prepare

$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=300 --max-requests=0 --num-threads=1 run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.19 (using bundled LuaJIT 2.1.0-beta2)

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
    reads/s:                      5998.75
    writes/s:                     3999.17
    fsyncs/s:                     12797.59

Throughput:
    read, MiB/s:                  93.73
    written, MiB/s:               62.49

General statistics:
    total time:                          300.0051s
    total number of events:              6838671

Latency (ms):
         min:                                    0.00
         avg:                                    0.04
         max:                                  129.46
         95th percentile:                        0.08
         sum:                               294614.90

Threads fairness:
    events (avg/stddev):           6838671.0000/0.00
    execution time (avg/stddev):   294.6149/0.00

```
The above is single-threaded. The following uses 32 threads.
```
$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=300 --max-requests=0 --num-threads=32 run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --num-threads is deprecated, use --threads instead
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.19 (using bundled LuaJIT 2.1.0-beta2)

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
    reads/s:                      18479.45
    writes/s:                     12319.70
    fsyncs/s:                     39436.17

Throughput:
    read, MiB/s:                  288.74
    written, MiB/s:               192.50

General statistics:
    total time:                          300.0393s
    total number of events:              21069361

Latency (ms):
         min:                                    0.00
         avg:                                    0.45
         max:                                  123.55
         95th percentile:                        1.64
         sum:                              9547894.18

Threads fairness:
    events (avg/stddev):           658417.5312/1098.35
    execution time (avg/stddev):   298.3717/0.02

```

Here is the result of using tool [fio](https://github.com/axboe/fio). 
* The read performance is great because SeaweedFS FUSE asynchronously caches both metadata and file content.
* The write performance may seem low, because SeaweedFS FUSE chooses to always commit to the remote storage first, instead of writing to local cache and claim success too early.

```
$ fio --name=sequential-read -directory=mm --rw=read --refill_buffers --bs=4M --size=4G
sequential-read: (g=0): rw=read, bs=(R) 4096KiB-4096KiB, (W) 4096KiB-4096KiB, (T) 4096KiB-4096KiB, ioengine=psync, iodepth=1
fio-3.19-68-gf09a77
Starting 1 process
sequential-read: Laying out IO file (1 file / 4096MiB)
Jobs: 1 (f=1): [R(1)][100.0%][r=965MiB/s][r=241 IOPS][eta 00m:00s]
sequential-read: (groupid=0, jobs=1): err= 0: pid=63589: Mon May 18 21:29:33 2020
  read: IOPS=91, BW=367MiB/s (385MB/s)(4096MiB/11159msec)
    clat (usec): min=456, max=338400, avg=10894.02, stdev=42980.01
     lat (usec): min=457, max=338401, avg=10894.28, stdev=42979.99
    clat percentiles (usec):
     |  1.00th=[   490],  5.00th=[   519], 10.00th=[   553], 20.00th=[   578],
     | 30.00th=[   594], 40.00th=[   611], 50.00th=[   627], 60.00th=[   644],
     | 70.00th=[   676], 80.00th=[   717], 90.00th=[   906], 95.00th=[ 47449],
     | 99.00th=[261096], 99.50th=[274727], 99.90th=[337642], 99.95th=[337642],
     | 99.99th=[337642]
   bw (  KiB/s): min=114003, max=1074894, per=98.18%, avg=369010.00, stdev=310212.57, samples=22
   iops        : min=   27, max=  262, avg=89.59, stdev=75.91, samples=22
  lat (usec)   : 500=2.34%, 750=81.45%, 1000=7.13%
  lat (msec)   : 2=0.39%, 10=0.20%, 20=0.10%, 50=3.61%, 100=0.68%
  lat (msec)   : 250=2.83%, 500=1.27%
  cpu          : usr=0.04%, sys=20.23%, ctx=10563, majf=0, minf=1060
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=1024,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=367MiB/s (385MB/s), 367MiB/s-367MiB/s (385MB/s-385MB/s), io=4096MiB (4295MB), run=11159-11159msec

$ fio --name=sequential-write -directory=mm --rw=write --refill_buffers --bs=4M --size=4G
sequential-write: (g=0): rw=write, bs=(R) 4096KiB-4096KiB, (W) 4096KiB-4096KiB, (T) 4096KiB-4096KiB, ioengine=psync, iodepth=1
fio-3.19-68-gf09a77
Starting 1 process
sequential-write: Laying out IO file (1 file / 4096MiB)
Jobs: 1 (f=1): [W(1)][100.0%][w=59.9MiB/s][w=14 IOPS][eta 00m:00s]
sequential-write: (groupid=0, jobs=1): err= 0: pid=63627: Mon May 18 21:31:31 2020
  write: IOPS=14, BW=56.2MiB/s (58.9MB/s)(4096MiB/72933msec); 0 zone resets
    clat (msec): min=3, max=958, avg=70.49, stdev=160.32
     lat (msec): min=3, max=958, avg=70.49, stdev=160.32
    clat percentiles (msec):
     |  1.00th=[    4],  5.00th=[    4], 10.00th=[    4], 20.00th=[    4],
     | 30.00th=[    5], 40.00th=[    5], 50.00th=[    5], 60.00th=[    5],
     | 70.00th=[    5], 80.00th=[    6], 90.00th=[  220], 95.00th=[  393],
     | 99.00th=[  793], 99.50th=[  818], 99.90th=[  944], 99.95th=[  961],
     | 99.99th=[  961]
   bw (  KiB/s): min=16286, max=122634, per=100.00%, avg=63938.80, stdev=24402.06, samples=130
   iops        : min=    3, max=   29, avg=14.92, stdev= 5.95, samples=130
  lat (msec)   : 4=23.83%, 10=56.25%, 250=11.82%, 500=4.39%, 750=2.05%
  lat (msec)   : 1000=1.66%
  cpu          : usr=1.03%, sys=2.79%, ctx=1963, majf=0, minf=35
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,1024,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
  WRITE: bw=56.2MiB/s (58.9MB/s), 56.2MiB/s-56.2MiB/s (58.9MB/s-58.9MB/s), io=4096MiB (4295MB), run=72933-72933msec
```

## Common Problems ##

### Unmount ###

Sometimes `weed mount` can not start if the last mount process was not cleaned up.

You can clean up with these commands. Try any of them until it works:

```
// on mac
sudo umount /the/mounted/dir
diskutil unmount force /the/mounted/dir
sudo umount -f /the/mounted/dir
sudo umount -l /the/mounted/dir

// on linux
sudo umount -f /the/mounted/dir
sudo umount -l /the/mounted/dir

```
### Still fail to mount on MacOS ###
From https://github.com/osxfuse/osxfuse/issues/358
> FUSE needs to register a virtual device for exchanging messages between the kernel and the actual file system implementation running in user space. The number of available device slots is limited by macOS. So if you are using other software like VMware, VirtualBox, TunTap, Intel HAXM, ..., that eat up all free device slots, FUSE will not be able to register its virtual device.

### Samba share mounted folder  ###
From https://github.com/chrislusf/seaweedfs/issues/936
The issue is with samba.conf. If you see NT_STATUS_ACCESS_DENIED error, try to add `force user` and `force group` to your samba.conf file.
```
[profiles]
   comment = Users profiles
   path = /home/chris/mm
   guest ok = yes
   browseable = yes
   create mask = 0775
   directory mask = 0775
   force user = root
   force group = root
```