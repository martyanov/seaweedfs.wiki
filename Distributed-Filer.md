The default weed filer is in standalone mode, storing file metadata on local LevelDB.
It is quite efficient to go through deep directory path and can handle
millions of files.

However, no SPOF is a must-have requirement for many projects.

SeaweedFS can utilize existing familiar data store, e.g., Cassandra, Mysql, Postgres, Redis, to store the filer metadata.

The following takes Cassandra as an example.

## Cassandra Setup

Here is the CQL to create the table.CassandraStore.
Optionally you can adjust the keyspace name and replication settings.
For production, you would want to set replication_factor to 3
if there are at least 3 Cassandra servers.

```cql
create keyspace seaweed WITH replication = {
  'class':'SimpleStrategy',
  'replication_factor':1
};

use seaweed;

 CREATE TABLE filemeta (
    directory varchar,
    name varchar,
    meta blob,
    PRIMARY KEY (directory, name)
 ) WITH CLUSTERING ORDER BY (name ASC);

```

## Create a filer.toml

Try run ```weed filer -h``` to see an example filer.toml file. The file should be under one of current directory, $HOME/.seaweedfs/, or /etc/seaweedfs/ folers.

Here is the shortest example for Cassandra

```bash
[cassandra]
enabled = true
keyspace="seaweedfs"
hosts=[
    "localhost:9042",
]
```

With the filer.toml file created, you can start ```weed filer```.

## See it in action

Now you can add/delete files

```bash
# POST a file and read it back
curl -F "filename=@README.md" "http://localhost:8888/path/to/sources/"
curl "http://localhost:8888/path/to/sources/README.md"
# POST a file with a new name and read it back
curl -F "filename=@Makefile" "http://localhost:8888/path/to/sources/new_name"
curl "http://localhost:8888/path/to/sources/new_name"
```

Or you can visit ```http://localhost:8888/``` to see the files and click around.

## Deployment Notes

Replication is controlled by the client side. The filer's default replication is "000". To enable it, start filer with similar option like this:

```bash
  -defaultReplicaPlacement=001
```

The same setting on master server would not take effect since filer will always use the specified or filer's default replication to write.

