To be compatible with Amazon S3 API, a separate "weed s3" command is provided.

"weed s3" will start a stateless gateway server to bridge the Amazon S3 API to SeaweedFS Filer.

Each bucket is stored in one collection, and mapped to folder /buckets/<bucket_name> by default.

A bucket can be deleted efficiently by deleting the whole collection.

Currently, the following APIs are supported.

* PutObject
* GetObject
* HeadObject
* DeleteObject
* ListObjectsV2
* ListObjectsV1
* PutBucket
* DeleteBucket
* HeadBucket
* ListBuckets

TODO:
* Add support to upload by multi partial uploads.
* Copy

Not planned:
* ACL
* Policy

The major difference with Amazon S3 is that the permission and access control are not implemented yet.
