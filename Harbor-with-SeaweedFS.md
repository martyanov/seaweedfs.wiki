Harbor https://github.com/goharbor/harbor is to store docker images.

There are two ways to use SeaweedFS as a storage backend for Harbor:
1. Use Harbor S3 storage backend with SeaweedFS S3.
2. Use Harbor file storage backend with SeaweedFS FUSE mount.

For better performance, use S3 API is recommended. This is because FUSE mount currently needs to save the file to a local folder, before uploading the file to SeaweedFS cluster.
