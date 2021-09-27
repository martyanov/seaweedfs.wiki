To be compatible with Amazon IAM API, a separate "weed iam" command is provided.

# How it works?
`weed iam` will start a stateless gateway server to bridge the Amazon IAM API to SeaweedFS Filer. For convenience, `weed server -iam` will start a master, a volume server, a filer, and the IAM gateway. And `weed filer -iam` can start a filer and the IAM gateway together also.

# Supported APIs

```
* CreateAccessKey
* CreateUser
* CreatePolicy
* CreateRole
* PutUserPolicy
* DeleteAccessKey
* DeleteUser
* GetUser
* ListUsers
* ListAccessKeys
```

# Authentication

By default, the access key and secret key to access weed iam is not authenticated. To enable credential based access, create an admin credentials to the example below
```
echo 's3.configure -access_key some_access_key1 -secret_key some_secret_key1 -user iam -actions Admin -apply' | weed shell
```