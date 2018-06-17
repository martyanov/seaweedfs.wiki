This page aims to consolidate the pages on the [[single-node filer|Directories and Files]] and [[distributed filer]] into one.

## Background

SeaweedFS comes with a lightweight "filer" server, which provides a RESTful wrapper around SeaweedFS's blob API, mapping content to a traditional file directory of paths. The files in filer can also be mounted to Linux or Mac with FUSE support.

## Backends

SeaweedFS's built-in filer supports three different backends (although pull requests to add more are always welcome).

The default backend, LevelDB, is for simple, non-distributed single nodes.

The other backends, Redis and Cassandra, are for clustering backing stores that can be distributed across several nodes at high scale.

The LevelDB backend is very capable and efficient; the main disadvantage it has, relative to the distributed backends, is that it presents a single point of failure. In "[pets vs. cattle][pvc]" terms, the LevelDB backend is only suitable for "pet" servers, while the Redis and Cassandra backends are suitable for "cattle" servers.

[pvc]: https://blog.engineyard.com/2014/pets-vs-cattle

## Initialization

The LevelDB and Redis backends need no initialization.

### Initializing the Cassandra backend

Here is the CQL to create the table used by SeaweedFS's Cassandra store, as well as a keyspace for specifying the replication strategy to use.

While the table name and field structure must match what is written here, you are free to rename the keyspace and use whatever replication settings you wish. For production, you would want to set replication_factor to 3
if there are at least 3 Cassandra servers.

```cql
create keyspace seaweedfs WITH replication = {
  'class':'SimpleStrategy',
  'replication_factor':1
};

use seaweedfs;

 CREATE TABLE filemeta (
    directory varchar,
    name varchar,
    meta blob,
    PRIMARY KEY (directory, name)
 ) WITH CLUSTERING ORDER BY (name ASC);
```

## Create a filer.toml file

Please create a filer.toml file in current directory, or ""$HOME/.seaweedfs/", or ""/etc/seaweedfs/".

Just run "weed filer -h" to see an up-to-date example. Here is one simpler copy. Remember to set enabled=true to pick one option.

```
[leveldb]
enabled = false
dir = "."					# directory to store level db files

[cassandra]
enabled = false
keyspace="seaweedfs"
hosts=[
	"localhost:9042",
]

[redis]
enabled = true
address  = "localhost:6379"
password = ""
db = 0

```

## Starting the Filer

To start the filer, after you have started the master and volume servers (with `weed server`, or `weed master` and `weed volume` respectively), you can start a filer server with `weed filer`:

```bash
weed filer
```

Alternatively, to start all servers in one shot, you can start a filer server alongside a master server and volume server with the `-filer` option to `weed server`:

```
# this is equivalent to `weed master`, `weed volume`, and `weed filer` together
weed server -filer
```

## Using the Filer

The filer provides a simple RESTful interface, where POST requests to a path upload the file content for that path, and GET requests retrieve the content for that path.

```
# POST a file and read it back
curl -F "filename=@README.md" "http://localhost:8888/path/to/sources/"
curl "http://localhost:8888/path/to/sources/README.md"

# POST a file with a new name and read it back
curl -F "filename=@Makefile" "http://localhost:8888/path/to/sources/new_name"
curl "http://localhost:8888/path/to/sources/new_name"
```

You may also request a "listing" for a directory:

```
# list sub folders and files
curl "http://localhost:8888/path/to/sources/?pretty=y"

# if lots of files under this folder, here is a way to efficiently paginate through all of them
curl "http://localhost:8888/path/to/sources/?lastFileName=abc.txt&limit=50&pretty=y"
```

## Mount the filer

On Mac, you would need to install [FUSE for macOS](https://osxfuse.github.io/)

```
weed mount -dir some_directory
```
After mounting, the directory will act just as a local directory.

The "weed mount" is well optimized. Only the file metadata is stored on filer server. The actual file contents are all read from and write to directly the volume servers.

## Upgrading from previous Filer storage
Upgrading is complicated since the storage format is very different.

Here are the basic steps:
1. Export all files from existing storage, including the full path, and fileId.
2. For each fileId, find out the size, mime type.
3. Register the file in the new filer, via SeaweedFiler CreateEntry() gRpc API. See [[Filer Commands and Operations]]
