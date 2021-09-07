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

It is also possible use mount and fuse subtype:

```bash
cp weed /sbin/weed
mount -t fuse.weed fuse /mnt -o "filer=localhost:8888,filer.path=/"
```

Or add weed as a mount subtype:

```bash
cp weed /sbin/mount.weed
mount -t weed fuse /mnt -o "filer=localhost:8888,filer.path=/"
```

To mount with multiple filers enclose filer parameter with quotes and separate servers with comma:

```bash
cp weed /sbin/mount.weed
mount -t weed fuse /mnt -o "filer='192.168.0.1:8888,192.168.0.2:8888',filer.path=/"
```

Now you can operate the SeaweedFS files, browsing or modifying directories and files, in local file system. 
To unmount, just shut it down the "weed mount".

#### Mount outside of a SeaweedFS cluster

In addition to connecting to filer server, `weed mount` also directly connects to volume servers directly for better performance. 
However, if the SeaweedFS cluster is started by Kubernetes or docker-compose and 
the volume servers only knows its own IP addresses inside the cluster, 
`weed mount` is not able to access the volume servers from outside of the cluster.

`weed mount -volumeServerAccess=[direct|publicUrl|filerProxy]` option can help here. You can choose to proxy the requests to volume servers via filer.
So only filer needs to be exposed. Or you can choose to expose the public URLs of volume servers.

#### Multiple mounts with multiple Filers of a SeaweedFS cluster

If there are multiple filers in a SeaweedFS cluster, whether the filers share the same filer store or not, they need to be started with
`weed filer -peers=filer1:port1,filer2:port2,filer3:port3`.

This is to ensure the updates from one filer can be transferred to the other filers. The filers would not be constantly querying the 
filer stores for updates. Instead, the filers will listen to each other for updates, which is more efficient.

So for the following topology, the updates from one mount can be propagated to other mounts. 

```

mount1 ---> filer1 ---> filer2 ---> mount2
                |
                +-----> filer3 ---> mount3
```

However, in most cases, one filer should be enough, since the mount will only get asynchronous metadata updates to filer,
and will read and write to the volume servers directly, one filer should be enough to handle most of the work.

```

filer ---- mount1
   |
   +------ mount2
   |
   +------ mount3

```

#### Mount directory on host from docker-compose

If docker compose is being used to manage the server (eg. https://github.com/chrislusf/seaweedfs/wiki/Getting-Started#with-compose) 
it's possible to mount a directory on the host with docker privileged mode like so:
```
  mount_1:
    # Mount my weed seaweed volume to host /weed path
    image: chrislusf/seaweedfs
    privileged: true
    pid: host
    entrypoint: 'nsenter -t 1 -m -u -n -i -- /usr/bin/weed mount -filer="localhost:8888,localhost:8889" -filer.path=/weed -dir=/weed'
    depends_on:
      - master
      - filer
```

### Weed Mount Architecture

`weed mount` has a persistent client connecting to Master, to get the location updates of all volumes.
There are no network round trip to lookup the volume id location.

`weed mount` also continuously synchronize all metadata updates with the Filer. So later reads would not need a network read from Filer, and the metadata reads, e.g., directory listings, are all local operations.

For reads:
1. Mount optionally lookups volume Id => Weed Filer => Weed Master
2. Mount Reads File Chunks => Weed Volume Servers

![](MountRead.png)

For writes:
1. Mount uploads data to Weed Volume Servers, and breaks the large files into chunks.
2. Mount writes the metadata and chunk information into Filer and then into Filer database.

![](MountWrite.png)

### Weed Mount Performance

Compared to any other distributed file systems, the `weed mount` performance should exceed most other solutions, or at least on par. This is because `weed mount` has multiple optimization techniques:
* asynchronously replicate the metadata updates to local db. There are no remote metadata read operations at all.
* cached most recently accessed data. 
* batch small writes into large writes.

Due to the limitation of FUSE and network IO, the performance of the mounted file system is expected to be less than local disk. `weed mount` still needs to write to remote filer server and volume servers to ensure data persistence.

So if your data is temporary local files, try to move the writes to other unmounted directories. If the data is shared across the distributed file system, the additional cost to write should be acceptable for most cases.

For example, you can create a soft link to a directory or a file on a local disk, and put temp data there.

#### Sysbench Benchmark Results

"sysbench" is used here. The mount command line is `weed mount -dir=xx -chunkSizeLimitMB=4`

If you have better benchmarking tools, please share your results.

```
$ brew install sysbench
$ cd /a/mounted/folder
$ sysbench --test=fileio --file-total-size=1G prepare

$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=60 --max-requests=0 --num-threads=1 --file-block-size=1m run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.19 (using bundled LuaJIT 2.1.0-beta2)

Running the test with following options:
Number of threads: 1
Initializing random number generator from current time


Extra file open flags: (none)
128 files, 8MiB each
1GiB total file size
Block size 1MiB
Number of IO requests: 0
Read/Write ratio for combined random IO test: 1.50
Periodic FSYNC enabled, calling fsync() each 100 requests.
Calling fsync() at the end of test, Enabled.
Using synchronous I/O mode
Doing random r/w test
Initializing worker threads...

Threads started!


File operations:
    reads/s:                      924.45
    writes/s:                     616.31
    fsyncs/s:                     1973.16

Throughput:
    read, MiB/s:                  924.45
    written, MiB/s:               616.31

General statistics:
    total time:                          60.0039s
    total number of events:              210726

Latency (ms):
         min:                                    0.02
         avg:                                    0.28
         max:                                   74.42
         95th percentile:                        1.25
         sum:                                59733.20

Threads fairness:
    events (avg/stddev):           210726.0000/0.00
    execution time (avg/stddev):   59.7332/0.00

```
The above is single-threaded. The following uses 16 threads.
```
$ sysbench --test=fileio --file-total-size=1G --file-test-mode=rndrw --max-time=60 --max-requests=0 --num-threads=16 --file-block-size=1m run
WARNING: the --test option is deprecated. You can pass a script name or path on the command line without any options.
WARNING: --num-threads is deprecated, use --threads instead
WARNING: --max-time is deprecated, use --time instead
sysbench 1.0.19 (using bundled LuaJIT 2.1.0-beta2)

Running the test with following options:
Number of threads: 16
Initializing random number generator from current time


Extra file open flags: (none)
128 files, 8MiB each
1GiB total file size
Block size 1MiB
Number of IO requests: 0
Read/Write ratio for combined random IO test: 1.50
Periodic FSYNC enabled, calling fsync() each 100 requests.
Calling fsync() at the end of test, Enabled.
Using synchronous I/O mode
Doing random r/w test
Initializing worker threads...

Threads started!


File operations:
    reads/s:                      1725.94
    writes/s:                     1150.83
    fsyncs/s:                     3715.03

Throughput:
    read, MiB/s:                  1725.94
    written, MiB/s:               1150.83

General statistics:
    total time:                          60.0184s
    total number of events:              393592

Latency (ms):
         min:                                    0.02
         avg:                                    2.43
         max:                                  473.23
         95th percentile:                       10.27
         sum:                               958314.10

Threads fairness:
    events (avg/stddev):           24599.5000/199.20
    execution time (avg/stddev):   59.8946/0.01

```

##### Sysbench Result Analysis
sysbench works on 128 files, 8MiB each. It will do random read and write on these files.

`weed mount` has default `cacheCapacityMB=1000`, but because the cache has different section for different sized chunks, the actual cache used for this workload is about 500MB. However, due to the randomness, the actual hit rate is not high.

Even with the cache, the data are persisted on the filer and volume servers first, then cached locally. 

#### FIO Benchmark

Here is the result of using tool [fio](https://github.com/axboe/fio). 
* The server and mount are restarted before each run.
* Mount disabled the local cache: `weed mount -dir=xx -cacheCapacityMB=0`

```
~$ # restart server and mount
~$ fio --name=sequential-write -directory=/Users/chris/tmp/mm/buckets/large --rw=write --refill_buffers --bs=4M --size=1G
sequential-write: (g=0): rw=write, bs=(R) 4096KiB-4096KiB, (W) 4096KiB-4096KiB, (T) 4096KiB-4096KiB, ioengine=psync, iodepth=1
fio-3.19-68-gf09a77
Starting 1 process
Jobs: 1 (f=1): [W(1)][-.-%][w=347MiB/s][w=86 IOPS][eta 00m:00s]
sequential-write: (groupid=0, jobs=1): err= 0: pid=35997: Wed Oct 21 11:44:07 2020
  write: IOPS=85, BW=343MiB/s (360MB/s)(1024MiB/2983msec); 0 zone resets
    clat (usec): min=2856, max=30851, avg=10274.44, stdev=5417.48
     lat (usec): min=2857, max=30851, avg=10277.07, stdev=5418.72
    clat percentiles (usec):
     |  1.00th=[ 2999],  5.00th=[ 3326], 10.00th=[ 3720], 20.00th=[ 5014],
     | 30.00th=[ 6718], 40.00th=[ 8029], 50.00th=[ 9634], 60.00th=[10945],
     | 70.00th=[12649], 80.00th=[15139], 90.00th=[17433], 95.00th=[20317],
     | 99.00th=[27395], 99.50th=[27657], 99.90th=[30802], 99.95th=[30802],
     | 99.99th=[30802]
   bw (  KiB/s): min=333868, max=374584, per=100.00%, avg=359157.80, stdev=15280.02, samples=5
   iops        : min=   81, max=   91, avg=87.40, stdev= 3.78, samples=5
  lat (msec)   : 4=12.50%, 10=42.19%, 20=39.84%, 50=5.47%
  cpu          : usr=11.10%, sys=31.02%, ctx=1152, majf=0, minf=34
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=0,256,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
  WRITE: bw=343MiB/s (360MB/s), 343MiB/s-343MiB/s (360MB/s-360MB/s), io=1024MiB (1074MB), run=2983-2983msec

~$ # restart server and mount again
~$ fio --name=sequential-write -directory=/Users/chris/tmp/mm/buckets/large --rw=read --refill_buffers --bs=4M --size=1G
sequential-write: (g=0): rw=read, bs=(R) 4096KiB-4096KiB, (W) 4096KiB-4096KiB, (T) 4096KiB-4096KiB, ioengine=psync, iodepth=1
fio-3.19-68-gf09a77
Starting 1 process
Jobs: 1 (f=1): [R(1)][60.0%][r=475MiB/s][r=118 IOPS][eta 00m:02s]
sequential-write: (groupid=0, jobs=1): err= 0: pid=98532: Sat Oct 24 22:16:20 2020
  read: IOPS=89, BW=360MiB/s (377MB/s)(1024MiB/2845msec)
    clat (usec): min=525, max=717102, avg=11108.30, stdev=50407.42
     lat (usec): min=525, max=717106, avg=11108.47, stdev=50407.60
    clat percentiles (usec):
     |  1.00th=[   529],  5.00th=[   537], 10.00th=[   537], 20.00th=[   545],
     | 30.00th=[   553], 40.00th=[   562], 50.00th=[   578], 60.00th=[   594],
     | 70.00th=[   611], 80.00th=[   627], 90.00th=[ 32113], 95.00th=[ 78119],
     | 99.00th=[114820], 99.50th=[124257], 99.90th=[717226], 99.95th=[717226],
     | 99.99th=[717226]
   bw (  KiB/s): min=56888, max=635165, per=100.00%, avg=430058.25, stdev=256091.25, samples=4
   iops        : min=   13, max=  155, avg=104.50, stdev=62.81, samples=4
  lat (usec)   : 750=89.45%, 1000=0.39%
  lat (msec)   : 50=0.39%, 100=8.59%, 250=0.78%, 750=0.39%
  cpu          : usr=0.04%, sys=16.03%, ctx=543, majf=0, minf=1060
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=256,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=360MiB/s (377MB/s), 360MiB/s-360MiB/s (377MB/s-377MB/s), io=1024MiB (1074MB), run=2845-2845msec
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
