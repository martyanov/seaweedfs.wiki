## Introduction

When talking about file systems, many people would assume directories, list files under a directory, etc. These are expected if we want to hook up SeaweedFS with linux by FUSE, or with Hadoop, etc.

### Sample usage

First, run ```weed filer -h``` to see an example ```filer.toml``` file. Copy it out and read it, create the data store if needed.

The simplest filer.toml can be:
```
[leveldb]
enabled = true
dir = "."					# directory to store level db files
```

Two ways to start a weed filer

```bash
# assuming you already started weed master and weed volume
weed filer

# Or assuming you have nothing started yet,
# this command starts master server, volume server, and filer in one shot. 
# It's strictly the same as starting them separately.
weed server -filer=true
```

Now you can add/delete files, and even browse the sub directories and files

```bash
# POST a file and read it back
curl -F "filename=@README.md" "http://localhost:8888/path/to/sources/"
curl "http://localhost:8888/path/to/sources/README.md"

# POST a file with a new name and read it back
curl -F "filename=@Makefile" "http://localhost:8888/path/to/sources/new_name"
curl "http://localhost:8888/path/to/sources/new_name"

# list sub folders and files
visit "http://localhost:8888/path/to/sources/"

# if lots of files under this folder, here is a way to efficiently paginate through all of them
visit "http://localhost:8888/path/to/sources/?lastFileName=abc.txt&limit=50"
```

### Design

A common file system would use inode to store meta data for each folder and file. The folder tree structure are usually linked. And sub folders and files are usually organized as an on-disk b+tree or similar variations. This scales well in terms of storage, but not well for fast file retrieval due to multiple disk access just for the file meta data, before even trying to get the file content.

SeaweedFS wants to make as small number of disk access as possible, yet still be able to store a lot of file metadata. So we need to think very differently.

We can take the following steps to map a full file path to the actual data block:

1. map <file_parent_directory, fileName> to <attributes, a list of file_id> Implemented by "weed filer" server.
2. map <file_id> to <data_blocks>. Implemented by default SeaweedFS master and volume servers.

#### Architecture

For file reads:
1. Filer lookup metadata from Filer Store, which can be Cassandra/Mysql/Postgres/Redis/LevelDB.
2. Filer lookup the volume id locations if not in the cache.
3. Filer read from volume servers and pass along to the read request.
![](FilerRead.png)

For file writes:
1. Client stream files to Filer
2. Filer uploads data to Weed Volume Servers, and break the large files into chunks.
3. Filer writes the metadata and chunk information into Filer store.

## Filer Store

#### Complexity

For one file retrieval, the (file_parent_directory, fileName)=>meta data lookup will be O(logN) for LSM tree or Btree implementations, where N is number of existing entries, or O(1) for Redis.

For file listing under a particular directory, the listing is just a simple scan for LSM tree or Btree, or O(1) for Redis.

For adding one file, the parent directories will be recursively created if not exists. And then the file entry will be created.

For file renaming, it is just O(1) operations, with deleting the old metadata and inserting the new metadata, without changing the actual file content on volume servers.

For directory renaming, it will be O(N) operations, with N as the number of files and folders underneath the to-be-renamed directory. This is because each of them will need to adjust the metadata. But still there are no change for the actual file content on volume servers.

### Comparing Storage Options

The Filer Store persists all file metadata and directory information.

| Filer Store Name | Lookup | number of entries in a folder | Scalability | Note |
| ---------------- | -- | -- | -- | -- |
| memory       | O(1)   | limited by memory | Local, Fast                | for testing only, no persistent storage |
| LevelDB      | O(logN)| unlimited | Local, Very Fast               | Default, fairly scalable |
| Redis        | O(1)   | limited   | Local or Distributed, Fastest  | one directory's sub file names are stored in one key~value entry |
| Cassandra    | O(logN)| unlimited | Local or Distributed, Very Fast|                   |
| MySql        | O(logN)| unlimited | Local or Distributed, Fast     | Easy to manage, export |
| PostGres     | O(logN)| unlimited | Local or Distributed, Fast     | Easy to manage, export |

### Extending Storage Options

For any new storage option, please implement the FilerStore interface. It should be fairly straight forward to implement. Welcome to contribute back.

### Use Cases

Clients can assess one "weed filer" via HTTP, list files under a directory, create files via HTTP POST, read files via HTTP POST directly.

Although one "weed filer" can only sits in one machine, you can start multiple "weed filer" on several machines, each "weed filer" instance running in its own collection, having its own namespace, but sharing the same SeaweedFS storage.

### Filer Scalability

Filer has two use cases.

When filer is used directly to upload and download files, in addition to file meta data, the filer also need to process the file content during read and write. So it's a good idea to add multiple filer servers. Having an nginx server in front of the filer servers to load balance the requests would be a good idea.

When filer is used to support "weed mount", the filer only provides file meta data retrieval. The actual file content are read and write directly between "weed mount" and "weed volume" servers. So the filer is limited only by the filer storage capability.



## Upgrading from previous Filer storage
Upgrading is complicated since the storage format is very different.

Here are the basic steps:
1. Export all files from existing storage, including the full path, and fileId.
2. For each fileId, find out the size, mime type.
3. Register the file in the new filer, via SeaweedFiler CreateEntry() gRpc API. See [[Filer Commands and Operations]]
