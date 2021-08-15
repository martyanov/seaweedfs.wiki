Nowadays, the trend is to go to cloud storage, since "everybody is doing it".

## Cloud is not for everyone
But after really using cloud storage, many users will find:

* The cloud cost is too high. On [[AWS S3|https://aws.amazon.com/s3/pricing/]], the storage cost is relatively cheap (but not really) around $0.023 per GB per month. But there are other costs which can add up quickly:
  * API cost for PUT, POST, LIST requests is $0.005 per 1000 requests
  * Transfer out cost is $0.09 per GB.
* The network latency is high.
* The response latency is not consistent.
* Any code changes may increase your total cost.
* It limits engineers' creativity and development speed in order to watch for cost.

## SeaweedFS can be a good choice

SeaweedFS can be good because:

* Freedom to read your own data! Any times that you want!
* Freedom to develop new features with a fixed budget.
* Faster high-capacity storage hardware is also getting cheaper.
* Local access latency.
* Avoid noisy neighbor problem.
* Cross data center replication gives high data redundancy and availability.

However, how to make SeaweedFS work with data already on cloud?

# SeaweedFS Remote Storage Cache

With this feature, SeaweedFS can cache data that is on cloud. It can cache metadata and file content. Given SeaweedFS unlimited scalability, the cache size is actually unlimited. Any local changes can be write back to the cloud asynchronously.

![SeaweedFS Remote Storage](https://raw.githubusercontent.com/chrislusf/seaweedfs/master/note/SeaweedFS_RemoteMount.png)

```
  [HDFS|Mount|HTTP|S3|WebDAV] <== Filer(metadata cache) <== Volume Servers (data cache) <== Cloud

  [HDFS|Mount|HTTP|S3|WebDAV] ==> Filer(metadata cache) ==> Volume Servers (data cache) ==> `weed filer.remote.sync` ==> Cloud
```

There are no format changes to the files on the cloud. The mounted files will be just normal files on the cloud storage, and can be consumed by the cloud ecosystem.

## Mount Remote Storage

The remote storage, e.g., AWS S3, can be [[configured|Configure Remote Storage]] and [[mounted|Mount Remote Storage]] directly to an empty folder in SeaweedFS.
```
# in "weed shell"
> remote.configure -name=cloud1 -type=s3 -access_key=xyz -secret_key=yyy
> remote.mount -dir=/path/to/xxx -remote=cloud1/bucket
```

On mount, all the metadata will be pulled down and cached to the local filer store.

The metadata will be used for all metadata operations, such as listing, directory traversal, read file size, compare file modification time, etc, which will be free and fast as usual, without any API calls to the cloud.

To fetch metadata changes in the remote storage, just sync the whole mounted directory or any sub directories:
```
# in "weed shell"
> remote.meta.sync -dir=/path/to/xxx
> remote.meta.sync -dir=/path/to/xxx/sub/folder
```
The local cache will get updated (except deletions). It is a light weight process and you can run it regularly.

## Cache/Uncache File Content

By default, the file content is [[cached|Cache Remote Storage]] to local volume servers on the first read.

Sometimes you may want to fetch all file content for a set of files. But trying to warm up the cache by open and read all files is not fun.
Here you can run command `remote.cache -dir=/path/to/xxx/cacheNeeded` in `weed shell`, which will cache all files under the specified directory.

Purge local cache, you can run `remote.uncache -dir=/path/to/xxx/cacheNeeded` in `weed shell`.

## Write Back Cache

Local changes are write back by the `weed filer.remote.sync` process, which is asynchronous and will not slow down any local operations.

If not starting `weed filer.remote.sync`, the data changes will not be propagated back to the cloud.

# Possible Use Cases

* Machine learning training jobs need to repeatedly visit a large set of files. Increase training speed and reduce API cost and network cost.
* Saving data files. With cloud capacity and storage tiering, saving data files there may be a good idea. This feature can save the programming effort.
* Run Spark/Flink jobs on mounted folders for faster computation.
* Multiple access methods, HDFS/HTTP/S3/WebDav/Mount, to access remote storage. No need to use one specific way to access remote storage.
* If you plan to move off cloud, you can start with SeaweedFS Remote Storage Cache. When you are happy with it, just stop the write back process (and cancel the monthly payment to the cloud vendor!).

# Continue to read
  * [[Configure Remote Storage]]
  * [[Mount Remote Storage]]
  * [[Cache Remote Storage]]
