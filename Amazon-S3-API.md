To be compatible with Amazon S3 API, a separate "weed s3" command is provided.

"weed s3" will start a stateless gateway server to bridge the Amazon S3 API to SeaweedFS Filer.

Each bucket is stored in one collection, and mapped to folder /buckets/<bucket_name> by default.

A bucket can be deleted efficiently by deleting the whole collection.

Currently, the following APIs are supported.

```
	// Object APIs
		// PutObject
		bucket.Methods("PUT").Path("/{object:.+}").HandlerFunc(s3a.PutObjectHandler)
		// GetObject
		bucket.Methods("GET").Path("/{object:.+}").HandlerFunc(s3a.GetObjectHandler)
		// HeadObject
		bucket.Methods("HEAD").Path("/{object:.+}").HandlerFunc(s3a.HeadObjectHandler)
		// DeleteObject
		bucket.Methods("DELETE").Path("/{object:.+}").HandlerFunc(s3a.DeleteObjectHandler)

	// Bucket APIs
		// PutBucket
		bucket.Methods("PUT").HandlerFunc(s3a.PutBucketHandler)
		// DeleteBucket
		bucket.Methods("DELETE").HandlerFunc(s3a.DeleteBucketHandler)
		// HeadBucket
		bucket.Methods("HEAD").HandlerFunc(s3a.HeadBucketHandler)

		// ListBuckets
		apiRouter.Methods("GET").Path("/").HandlerFunc(s3a.ListBucketsHandler)

```

TODO:
* Add support to upload by multi partial uploads.
* Copy

Not planned:
* ACL
* Policy

The major difference with Amazon S3 is that the permission and access control are not implemented yet.
