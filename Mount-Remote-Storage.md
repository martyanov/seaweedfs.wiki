After [[Configure Remote Storage]], you will get a storage name `cloud1`.

## Mount a Remote Storage
Now you can run `remote.mount` in `weed shell`:
```
> remote.mount -h
Usage of remote.mount:
  -dir string
    	a directory in filer
  -nonempty
    	allows the mounting over a non-empty directory
  -remote string
    	a directory in remote storage, ex. <storageName>/<bucket>/path/to/dir

> help remote.mount
  remote.mount	# mount remote storage and pull its metadata

	# assume a remote storage is configured to name "s3_1"
	remote.configure -name=cloud1 -type=s3 -access_key=xyz -secret_key=yyy

	# mount and pull one bucket
	remote.mount -dir=/xxx -remote=cloud1/bucket
	# mount and pull one directory in the bucket
	remote.mount -dir=/xxx -remote=cloud1/bucket/dir1

	# after mount, start a separate process to write updates to remote storage
	weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=/xxx

```

With `remote.mount`, you can mount one bucket or any directory in the bucket.

## Cache Metadata

This `remote.mount` operation will pull down all metadata from the remote storage. 

Later, any metadata operations will be fast to just read local metadata.

`remote.unmount` will drop all local metadata and cached file content.

### Repeatedly Update Metadata

Sometimes the data on the cloud has changes and local metadata becomes stale. To `unmount` first and `mount` again can work but costly, since all data has to be cached again. 

To refresh the metadata changes, you can run this on the mounted directory or any sub directories, e.g.:
```
	remote.meta.sync -dir=/xxx
	remote.meta.sync -dir=/xxx/sub/dir
```
This will update local metadata accordingly and still keep file contents that are not changed.

If the data on the cloud can changed often, you can create a cronjob to run it. Or you can add this command to the admin scripts defined in `master.toml`, to run it regularly.

## Write Back changes to Remote Storage

If the mounted directory is only for reading, you can start to use it.

If you want to change files in the mounted directory, a separate process `weed filer.remote.sync -dir=xxx` should be started.
This process will listen to filer change events, and write any changes back to the remote storage.

```
weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=xxx
```

## Unmount a Remote Storage

Similarly, running `remote.unmount -dir=xxx` can unmount a remote storage. However, this means all cached data and metadata will be lost.
And if `weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=xxx` was not run, the updated local data have not been uploaded to the remote storage, so these local changes will be lost.

## Benefits to Cache Metadata

### Speed up meta data operations

This will greatly speed up metadata operations, such as file listing, directory traversal, check file size, read file modification time, etc. This operations usually are repeated often. Adding up all the network calls to the remote storage will slow down operations quite a bit.

### Reduce API cost

Also, this will avoid API calls to the cloud storage. The price for API calls usually is not cheap. 

For PUT, COPY, POST, LIST requests, they cost $0.005 per 1,000 requests on [[AWS S3|https://aws.amazon.com/s3/pricing/]].

The cost can often surprise you and your team. Some inadvertent programming logic loop changes may 10x your cost.

With SeaweedFS caching meta data, all requests are executed locally. The actual cost to read cloud metadata is reduced to minimum: Just Once!

### Increase Productivity

Another important factor to use remote storage is that it gives your software engineers FREEDOM!

Cloud gives your scalability, but limit you on cost. Because of cost concern, your software engineers have to jump through unnecessary hoops. This costs more time and effort, limits their creativity and productivity. The project will take more resources or get delayed.

