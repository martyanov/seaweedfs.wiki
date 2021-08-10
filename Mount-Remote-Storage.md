After [[Configure Remote Storage]], you will get a storage name `cloud1`.

## Mount a Remote Storage
Now you can run `remote.mount` in `weed shell`:
```
> help remote.mount
  remote.mount	# mount remote storage and pull its metadata

	# assume a remote storage is configured to name "s3_1"
	remote.configure -name=cloud1 -type=s3 -access_key=xxx -secret_key=yyy

	# mount and pull one bucket
	remote.mount -dir=xxx -remote=cloud1/bucket
	# mount and pull one directory in the bucket
	remote.mount -dir=xxx -remote=cloud1/bucket/dir1

	# after mount, start a separate process to write updates to remote storage
	weed filer.remote.sync -filer=<filerHost>:<filerPort> -dir=xxx

```

With `remote.mount`, you can mount one bucket or one of the directory in the bucket.

## Cache Metadata

This operation will pull down all metadata from the remote storage. 

Later, any metadata operations can be invoked locally, and respond very fast.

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
This will greatly speed up metadata operations, such as file listing, directory traversal, check file size, read file modification time, etc. This operations usually are repeated often. Adding up all the network calls to the remote storage will slow down operations quite a lot.

### Reduce API cost
Also, this will avoid API calls to the remote storage. The price for API calls usually is not cheap. 

For PUT, COPY, POST, LIST requests, they cost $0.005 per 1,000 requests on [[AWS S3|https://aws.amazon.com/s3/pricing/]].

And this is a cost which can often surprise you or your team. Some inadvertent programming logic loop changes may 10x your cost.

With SeaweedFS cacheing meta data, all requests are executed locally. The actual cost to read meta data is reduced to minimum: Just Once!

### Freedom of programmers

Another important factor to use remote storage is that it gives your software engineers FREEDOM!

Cloud gives your scalability, but limit you on cost. Because of cost concern, your software engineers have to jump within the cost hoops. 
This costs more time and effort, limits their creativity, and reduces ROI.
