# Intro

The [[Mount Remote Storage]] feature can mount one remote storage folder to one local folder.
```
# in "weed shell"
> remote.mount -dir=/xxx -remote=cloud1/bucket
```

However, you may have multiple buckets in one cloud storage. How to synchronize them automatically?

# Design

The `weed filer.remote.sync -createBucketAt=cloud1` process has these features:
* The new buckets will be automatically mounted.
* If any buckets are created or deleted, the remote storage will also create or delete the corresponding buckets.
* Upload all changes under `/buckets` to remote storage.

To do so, the `weed filer.remote.sync` process needs to know the default remote storage to create the new bucket.

# Usage

## Mount all existing remote buckets as local buckets

If there are some existing buckets, run this to mount all of them as local buckets and synchronize their metadata to the local SeaweedFS cluster.

```
# in "weed shell"
> remote.mount.buckets -remote=cloud1 -apply
```

## Upload local changes in `/buckets`

Start a `weed filer.remote.sync` and let it run continuously.

If new buckets are created locally, this will also automatically create new buckets in the specified remote storage.

It is OK to pause it, and resume.
It is also OK to change the `-createBucketAt=xxx` value to a different one, since it only affects new bucket creation.

```
$ weed filer.remote.sync -createBucketAt=cloud1
synchronize /buckets, default new bucket creation in cloud1 ...
```

In some cloud storage vendor, the bucket names need to be unique. To address that, run it with `-createBucketWithRandomSuffix` option.
It will create bucket as `localBucketName-xxxx`, appending a random number as the suffix.
```
$ weed filer.remote.sync -createBucketAt=cloud1 -createBucketWithRandomSuffix
```



## Cache or uncache
The basic implementation mechanism is the same as other mounted folders.
You may need to create a cronjob to run it periodically.
```
# in "weed shell"

# cache all pdf files in all mounted buckets
> remote.cache -include=*.pdf

# cache all pdf files in a bucket
> remote.cache -dir=/buckets/some-bucket -include=*.pdf

# uncache all files older than 1 hour and larger than 10KB
> remote.uncache -minAge=3600 -minSize=10240
```
