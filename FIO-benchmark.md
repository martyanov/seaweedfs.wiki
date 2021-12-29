# FIO Benchmark

Here is the result of using tool [fio](https://github.com/axboe/fio). 
* The server and mount are restarted before each run.

# Prepare A file

Go to any mounted directory:

```
fio --randrepeat=1 --name=test --filename=fiotest --bs=128k --iodepth=1 --size=10G

```

# Random Read

Random Read with 4KB, 128KB and 2MB block sizes, with direct IO enabled.

```
$ fio --randrepeat=1 --name=test --filename=fiotest --bs=4k --iodepth=1 --readwrite=randread --size=10G -direct=1
test: (g=0): rw=randread, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [r(1)][100.0%][r=5972KiB/s][r=1493 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=17278: Tue Dec 28 13:07:47 2021
  read: IOPS=1376, BW=5504KiB/s (5636kB/s)(10.0GiB/1905070msec)
    clat (nsec): min=0, max=67454k, avg=724310.61, stdev=74651.05
     lat (nsec): min=0, max=67454k, avg=724502.93, stdev=74659.30
    clat percentiles (usec):
     |  1.00th=[  660],  5.00th=[  676], 10.00th=[  685], 20.00th=[  701],
     | 30.00th=[  701], 40.00th=[  709], 50.00th=[  717], 60.00th=[  725],
     | 70.00th=[  734], 80.00th=[  742], 90.00th=[  758], 95.00th=[  775],
     | 99.00th=[  889], 99.50th=[ 1139], 99.90th=[ 1483], 99.95th=[ 1663],
     | 99.99th=[ 2278]
   bw (  KiB/s): min= 4968, max= 6128, per=100.00%, avg=5508.64, stdev=50.73, samples=3793
   iops        : min= 1242, max= 1532, avg=1376.89, stdev=12.68, samples=3793
  lat (nsec)   : 2=0.01%
  lat (usec)   : 100=0.01%, 750=87.03%, 1000=12.30%
  lat (msec)   : 2=0.64%, 4=0.03%, 10=0.01%, 100=0.01%
  cpu          : usr=0.48%, sys=1.20%, ctx=2631575, majf=5, minf=29
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2621440,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=5504KiB/s (5636kB/s), 5504KiB/s-5504KiB/s (5636kB/s-5636kB/s), io=10.0GiB (10.7GB), run=1905070-1905070msec



$ fio --randrepeat=1 --name=test --filename=fiotest --bs=128k --iodepth=1 --readwrite=randread --size=10G -direct=1
test: (g=0): rw=randread, bs=(R) 128KiB-128KiB, (W) 128KiB-128KiB, (T) 128KiB-128KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [r(1)][98.7%][r=139MiB/s][r=1110 IOPS][eta 00m:01s]
test: (groupid=0, jobs=1): err= 0: pid=21569: Tue Dec 28 16:59:29 2021
  read: IOPS=1079, BW=135MiB/s (141MB/s)(10.0GiB/75889msec)
    clat (usec): min=790, max=6740, avg=923.86, stdev=111.89
     lat (usec): min=790, max=6741, avg=924.06, stdev=111.91
    clat percentiles (usec):
     |  1.00th=[  832],  5.00th=[  848], 10.00th=[  857], 20.00th=[  873],
     | 30.00th=[  881], 40.00th=[  889], 50.00th=[  898], 60.00th=[  906],
     | 70.00th=[  922], 80.00th=[  947], 90.00th=[ 1004], 95.00th=[ 1074],
     | 99.00th=[ 1401], 99.50th=[ 1565], 99.90th=[ 2311], 99.95th=[ 2474],
     | 99.99th=[ 2868]
   bw (  KiB/s): min=115785, max=144000, per=100.00%, avg=138291.78, stdev=4500.30, samples=151
   iops        : min=  904, max= 1125, avg=1080.05, stdev=35.17, samples=151
  lat (usec)   : 1000=89.92%
  lat (msec)   : 2=9.94%, 4=0.14%, 10=0.01%
  cpu          : usr=0.39%, sys=10.24%, ctx=82736, majf=0, minf=61
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=81920,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=135MiB/s (141MB/s), 135MiB/s-135MiB/s (141MB/s-141MB/s), io=10.0GiB (10.7GB), run=75889-75889msec



$ fio --randrepeat=1 --name=test --filename=fiotest --bs=2m --iodepth=1 --readwrite=randread --size=10G -direct=1
test: (g=0): rw=randread, bs=(R) 2048KiB-2048KiB, (W) 2048KiB-2048KiB, (T) 2048KiB-2048KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [r(1)][100.0%][r=695MiB/s][r=347 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=21575: Tue Dec 28 17:00:10 2021
  read: IOPS=336, BW=672MiB/s (705MB/s)(10.0GiB/15227msec)
    clat (usec): min=2630, max=6284, avg=2968.73, stdev=282.67
     lat (usec): min=2630, max=6285, avg=2969.09, stdev=282.68
    clat percentiles (usec):
     |  1.00th=[ 2704],  5.00th=[ 2737], 10.00th=[ 2737], 20.00th=[ 2769],
     | 30.00th=[ 2802], 40.00th=[ 2802], 50.00th=[ 2868], 60.00th=[ 2933],
     | 70.00th=[ 2999], 80.00th=[ 3163], 90.00th=[ 3359], 95.00th=[ 3523],
     | 99.00th=[ 3949], 99.50th=[ 4113], 99.90th=[ 4555], 99.95th=[ 4883],
     | 99.99th=[ 6259]
   bw (  KiB/s): min=639236, max=716596, per=100.00%, avg=689137.23, stdev=20736.67, samples=30
   iops        : min=  312, max=  349, avg=335.97, stdev=10.04, samples=30
  lat (msec)   : 4=99.22%, 10=0.78%
  cpu          : usr=0.19%, sys=11.65%, ctx=5382, majf=0, minf=540
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5120,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=672MiB/s (705MB/s), 672MiB/s-672MiB/s (705MB/s-705MB/s), io=10.0GiB (10.7GB), run=15227-15227msec





```



# Sequential Read

Sequential Read with 4KB, 128KB and 2MB block sizes.

```

$ fio --randrepeat=1 --name=test --filename=fiotest --bs=4k --iodepth=1 --readwrite=read --size=10G
test: (g=0): rw=read, bs=(R) 4096B-4096B, (W) 4096B-4096B, (T) 4096B-4096B, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=62.5MiB/s][r=16.0k IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=17758: Tue Dec 28 13:18:42 2021
  read: IOPS=18.1k, BW=70.6MiB/s (74.1MB/s)(10.0GiB/144983msec)
    clat (usec): min=32, max=3994, avg=54.07, stdev=103.98
     lat (usec): min=32, max=3994, avg=54.17, stdev=103.99
    clat percentiles (usec):
     |  1.00th=[   37],  5.00th=[   38], 10.00th=[   40], 20.00th=[   41],
     | 30.00th=[   43], 40.00th=[   44], 50.00th=[   45], 60.00th=[   47],
     | 70.00th=[   49], 80.00th=[   51], 90.00th=[   64], 95.00th=[   82],
     | 99.00th=[  131], 99.50th=[  176], 99.90th=[ 2278], 99.95th=[ 2507],
     | 99.99th=[ 2868]
   bw (  KiB/s): min=61829, max=85126, per=100.00%, avg=72414.51, stdev=5820.48, samples=288
   iops        : min=15457, max=21281, avg=18103.35, stdev=1455.10, samples=288
  lat (usec)   : 50=74.33%, 100=23.25%, 250=2.03%, 500=0.16%, 750=0.02%
  lat (usec)   : 1000=0.01%
  lat (msec)   : 2=0.02%, 4=0.17%
  cpu          : usr=3.58%, sys=9.43%, ctx=2628692, majf=0, minf=33
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=2621440,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=70.6MiB/s (74.1MB/s), 70.6MiB/s-70.6MiB/s (74.1MB/s-74.1MB/s), io=10.0GiB (10.7GB), run=144983-144983msec



$ fio --randrepeat=1 --name=test --filename=fiotest --bs=128k --iodepth=1 --readwrite=read --size=10G
test: (g=0): rw=read, bs=(R) 128KiB-128KiB, (W) 128KiB-128KiB, (T) 128KiB-128KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=422MiB/s][r=3376 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=17751: Tue Dec 28 13:15:01 2021
  read: IOPS=4606, BW=576MiB/s (604MB/s)(10.0GiB/17783msec)
    clat (usec): min=87, max=4389, avg=215.06, stdev=374.81
     lat (usec): min=87, max=4389, avg=215.23, stdev=374.81
    clat percentiles (usec):
     |  1.00th=[   96],  5.00th=[  103], 10.00th=[  108], 20.00th=[  115],
     | 30.00th=[  121], 40.00th=[  127], 50.00th=[  131], 60.00th=[  139],
     | 70.00th=[  147], 80.00th=[  161], 90.00th=[  229], 95.00th=[  453],
     | 99.00th=[ 2147], 99.50th=[ 2737], 99.90th=[ 3097], 99.95th=[ 3228],
     | 99.99th=[ 3392]
   bw (  KiB/s): min=422603, max=837216, per=100.00%, avg=591676.03, stdev=138897.76, samples=35
   iops        : min= 3301, max= 6540, avg=4622.09, stdev=1085.18, samples=35
  lat (usec)   : 100=2.55%, 250=88.51%, 500=4.51%, 750=1.06%, 1000=0.16%
  lat (msec)   : 2=1.34%, 4=1.87%, 10=0.01%
  cpu          : usr=1.37%, sys=9.27%, ctx=84343, majf=0, minf=63
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=81920,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=576MiB/s (604MB/s), 576MiB/s-576MiB/s (604MB/s-604MB/s), io=10.0GiB (10.7GB), run=17783-17783msec


$ fio --randrepeat=1 --name=test --filename=fiotest --bs=2m --iodepth=1 --readwrite=read --size=10G
test: (g=0): rw=read, bs=(R) 2048KiB-2048KiB, (W) 2048KiB-2048KiB, (T) 2048KiB-2048KiB, ioengine=psync, iodepth=1
fio-3.28
Starting 1 process
Jobs: 1 (f=1): [R(1)][100.0%][r=818MiB/s][r=408 IOPS][eta 00m:00s]
test: (groupid=0, jobs=1): err= 0: pid=17754: Tue Dec 28 13:15:49 2021
  read: IOPS=405, BW=811MiB/s (850MB/s)(10.0GiB/12631msec)
    clat (usec): min=1575, max=5896, avg=2460.19, stdev=415.67
     lat (usec): min=1575, max=5897, avg=2460.63, stdev=415.67
    clat percentiles (usec):
     |  1.00th=[ 1745],  5.00th=[ 2114], 10.00th=[ 2147], 20.00th=[ 2180],
     | 30.00th=[ 2212], 40.00th=[ 2245], 50.00th=[ 2278], 60.00th=[ 2311],
     | 70.00th=[ 2474], 80.00th=[ 2933], 90.00th=[ 3163], 95.00th=[ 3261],
     | 99.00th=[ 3458], 99.50th=[ 3556], 99.90th=[ 4080], 99.95th=[ 5276],
     | 99.99th=[ 5866]
   bw (  KiB/s): min=793956, max=840414, per=100.00%, avg=830840.24, stdev=9138.33, samples=25
   iops        : min=  387, max=  410, avg=405.20, stdev= 4.52, samples=25
  lat (msec)   : 2=2.40%, 4=97.46%, 10=0.14%
  cpu          : usr=0.35%, sys=11.60%, ctx=5311, majf=0, minf=541
  IO depths    : 1=100.0%, 2=0.0%, 4=0.0%, 8=0.0%, 16=0.0%, 32=0.0%, >=64=0.0%
     submit    : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     complete  : 0=0.0%, 4=100.0%, 8=0.0%, 16=0.0%, 32=0.0%, 64=0.0%, >=64=0.0%
     issued rwts: total=5120,0,0,0 short=0,0,0,0 dropped=0,0,0,0
     latency   : target=0, window=0, percentile=100.00%, depth=1

Run status group 0 (all jobs):
   READ: bw=811MiB/s (850MB/s), 811MiB/s-811MiB/s (850MB/s-850MB/s), io=10.0GiB (10.7GB), run=12631-12631msec




```