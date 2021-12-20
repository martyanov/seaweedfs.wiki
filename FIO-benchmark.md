# FIO Benchmark

Here is the result of using tool [fio](https://github.com/axboe/fio). 
* The server and mount are restarted before each run.
* Mount disabled the local cache: `weed mount -dir=xx -cacheCapacityMB=0`

# Prepare A file

```
fio --randrepeat=1 --name=test --filename=fiotest --bs=4k --iodepth=1 --size=10G
cp fiotest /mnt/seaweedfs/

```

# Random Read

Random Read of 4KB and 128KB block size.

```
$ fio --randrepeat=1 --name=test --filename=/mnt/seaweedfs/fiotest --bs=4k --iodepth=1 --readwrite=randread --size=10G
test: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
^Cbs: 1 (f=1): [r(1)][1.6%][r=2889KiB/s][r=722 IOPS][eta 57m:35s]
fio: terminating on signal 2

test: (groupid=0, jobs=1): err= 0: pid=38982: Sun Dec 19 22:24:36 2021
  read: IOPS=747, BW=2991KiB/s (3063kB/s)(159MiB/54594msec)
    clat (usec): min=1113, max=21902, avg=1334.34, stdev=282.19
     lat (usec): min=1113, max=21902, avg=1334.58, stdev=282.21
    clat percentiles (usec):
     |  1.00th=[ 1156],  5.00th=[ 1188], 10.00th=[ 1188], 20.00th=[ 1221],
     | 30.00th=[ 1221], 40.00th=[ 1237], 50.00th=[ 1270], 60.00th=[ 1287],
     | 70.00th=[ 1319], 80.00th=[ 1369], 90.00th=[ 1500], 95.00th=[ 1827],
     | 99.00th=[ 2376], 99.50th=[ 2507], 99.90th=[ 2933], 99.95th=[ 3261],
     | 99.99th=[ 6259]
   bw (  KiB/s): min= 2730, max= 3049, per=100.00%, avg=2995.19, stdev=46.36, samples=108
   iops        : min=  682, max=  762, avg=748.51, stdev=11.58, samples=108
  lat (msec)   : 2=96.10%, 4=3.88%, 10=0.01%, 20=0.01%, 50=0.01%
  cpu          : usr=0.34%, sys=2.04%, ctx=41204, majf=0, minf=30
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=40820,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=2991KiB/s (3063kB/s), 2991KiB/s-2991KiB/s (3063kB/s-3063kB/s), io=159MiB (167MB), run=54594-54594msec


tmp$ fio --randrepeat=1 --name=test --filename=/mnt/seaweedfs/fiotest --bs=128k --iodepth=1 --readwrite=randread --size=10G
test: (g=0): rw=randread, bs=(R) 128KiB-128KiB, (W) 128KiB-128KiB, (T) 128KiB-128KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [r(1)][100.0%][r=69.9MiB/s][r=559 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=38990: Sun Dec 19 22:27:11 2021
  read: IOPS=578, BW=72.3MiB/s (75.8MB/s)(10.0GiB/141631msec)
    clat (usec): min=11, max=111566, avg=1725.12, stdev=713.93
     lat (usec): min=11, max=111566, avg=1725.41, stdev=713.95
    clat percentiles (usec):
     |  1.00th=[ 1385],  5.00th=[ 1434], 10.00th=[ 1467], 20.00th=[ 1516],
     | 30.00th=[ 1549], 40.00th=[ 1582], 50.00th=[ 1614], 60.00th=[ 1680],
     | 70.00th=[ 1745], 80.00th=[ 1844], 90.00th=[ 2073], 95.00th=[ 2442],
     | 99.00th=[ 2966], 99.50th=[ 3228], 99.90th=[ 4686], 99.95th=[ 6652],
     | 99.99th=[20841]
   bw (  KiB/s): min=37632, max=81269, per=100.00%, avg=74120.04, stdev=5098.60, samples=281
   iops        : min=  294, max=  634, avg=578.68, stdev=39.85, samples=281
  lat (usec)   : 20=0.03%, 50=0.02%
  lat (msec)   : 2=87.97%, 4=11.82%, 10=0.13%, 20=0.01%, 50=0.01%
  lat (msec)   : 100=0.01%, 250=0.01%
  cpu          : usr=0.33%, sys=13.24%, ctx=84257, majf=0, minf=65
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=81920,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=72.3MiB/s (75.8MB/s), 72.3MiB/s-72.3MiB/s (75.8MB/s-75.8MB/s), io=10.0GiB (10.7GB), run=141631-141631msec
```

# Sequential Read

Sequential read with 128KB and 2MB block size.

```
$ fio --randrepeat=1 --name=test --filename=/mnt/seaweedfs/fiotest --bs=128k --iodepth=1 --readwrite=read --size=10G
test: (g=0): rw=read, bs=(R) 128KiB-128KiB, (W) 128KiB-128KiB, (T) 128KiB-128KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=480MiB/s][r=3840 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=39329: Sun Dec 19 22:40:00 2021
  read: IOPS=3817, BW=477MiB/s (500MB/s)(10.0GiB/21461msec)
    clat (usec): min=12, max=106212, avg=261.27, stdev=4759.85
     lat (usec): min=12, max=106213, avg=261.36, stdev=4759.85
    clat percentiles (usec):
     |  1.00th=[   15],  5.00th=[   16], 10.00th=[   17], 20.00th=[   17],
     | 30.00th=[   18], 40.00th=[   18], 50.00th=[   18], 60.00th=[   18],
     | 70.00th=[   19], 80.00th=[   19], 90.00th=[   20], 95.00th=[   22],
     | 99.00th=[   35], 99.50th=[   39], 99.90th=[93848], 99.95th=[94897],
     | 99.99th=[98042]
   bw (  KiB/s): min=397433, max=549482, per=99.95%, avg=488367.48, stdev=25220.32, samples=42
   iops        : min= 3104, max= 4292, avg=3814.90, stdev=197.09, samples=42
  lat (usec)   : 20=92.15%, 50=7.54%, 100=0.03%, 250=0.01%, 750=0.01%
  lat (msec)   : 2=0.01%, 4=0.01%, 10=0.01%, 20=0.01%, 50=0.01%
  lat (msec)   : 100=0.26%, 250=0.01%
  cpu          : usr=0.43%, sys=19.07%, ctx=5454, majf=0, minf=66
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=81920,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=477MiB/s (500MB/s), 477MiB/s-477MiB/s (500MB/s-500MB/s), io=10.0GiB (10.7GB), run=21461-21461msec



$ fio --randrepeat=1 --name=test --filename=/mnt/seaweedfs/fiotest --bs=2m --iodepth=1 --readwrite=read --size=10G
test: (g=0): rw=read, bs=(R) 2048KiB-2048KiB, (W) 2048KiB-2048KiB, (T) 2048KiB-2048KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=452MiB/s][r=225 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=39207: Sun Dec 19 22:36:44 2021
  read: IOPS=237, BW=475MiB/s (498MB/s)(10.0GiB/21556msec)
    clat (usec): min=214, max=120327, avg=4207.11, stdev=18856.64
     lat (usec): min=214, max=120327, avg=4207.24, stdev=18856.63
    clat percentiles (usec):
     |  1.00th=[   221],  5.00th=[   239], 10.00th=[   249], 20.00th=[   251],
     | 30.00th=[   255], 40.00th=[   258], 50.00th=[   262], 60.00th=[   269],
     | 70.00th=[   273], 80.00th=[   285], 90.00th=[   306], 95.00th=[   404],
     | 99.00th=[ 94897], 99.50th=[ 98042], 99.90th=[104334], 99.95th=[116917],
     | 99.99th=[120062]
   bw (  KiB/s): min=389322, max=548864, per=99.73%, avg=485143.86, stdev=32739.82, samples=42
   iops        : min=  190, max=  268, avg=236.64, stdev=15.96, samples=42
  lat (usec)   : 250=14.61%, 500=81.07%, 750=0.06%
  lat (msec)   : 10=0.02%, 20=0.06%, 50=0.02%, 100=3.95%, 250=0.21%
  cpu          : usr=0.06%, sys=19.52%, ctx=6136, majf=0, minf=545
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5120,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=475MiB/s (498MB/s), 475MiB/s-475MiB/s (498MB/s-498MB/s), io=10.0GiB (10.7GB), run=21556-21556msec
```