Here we talk about using `weed filer -peers=...`, which achieves two purposes:
1. Aggregate filer meta data changes from peers
2. Replay filer meta data changes to local filer store

# FUSE mount with multiple filers

The first point is tightly related to FUSE Mount, which streams filer meta data changes from one filer. 

So when using multiple filers, this `-peers=xxx` option is needed. If not, a FUSE mount can only see the changes applied to the connected filer. This is required when the filers are using either shared or dedicated filer stores.

```
  FUSE mount <----> filer1 -- filer2
                       \       /
                        \     /
                         filer3
```

# File Store Replication

The second point is about metadata replication. 

This `-peers=...` can synchronize the meta data in the filer stores. If filers are using shared filer stores, this is optional.

It can also enables Active-Active or one-directional replication.

## Use Cases

For filer stores using shared filer stores, such as shared Mysql/Postgres/Cassandra/Redis/Sqlite/ElasticSearch/etc in [[Filer-Stores]], this is not really needed, since all filers are stateless, and there are no need to replicate the meta data back to the same filer store.

But if each filer has its own filer store, usually with the default local Leveldb, or even with a dedicated Mysql/Postgres/Cassandra/Redis/Sqlite/etc store, this would be very useful.

Sometimes you may want to replicate the existing store to a new filer store, or move to a new filer store, this would also be useful.

### One-Directional Replication

When starting a filer, set the `-peers` option, to receive updates from the peers.

Assuming there is a separate filer.toml for each filer, and a filer is already running at `localhost:8888`, this command will replicate metadata in `localhost:8888` to `localhost:8889`.

```
weed filer -port=8889 -peers=localhost:8888
```

### Active-Active Replication

```
weed filer -port=8888 -peers=localhost:8888,localhost:8889
weed filer -port=8889 -peers=localhost:8888,localhost:8889
```


# Example Topologies

* Multiple filers with leveldb stores

```
filer1(leveldb) <-> filer2(leveldb) <-> filer3(leveldb) 

weed filer -peers=<filer1:port1>,<filer2:port2>,<filer3:port3>

```

* Two filers are fine. There is no requirements for number of filers.

```
filer1(leveldb) <-> filer2(leveldb)

weed filer -peers=<filer1:port1>,<filer2:port2>

```

* Two filers with different stores are also fine. Of course, you will need a different `filer.toml`.

```
filer1(leveldb) <-> filer2(elastic search)

weed filer -peers=<filer1:port1>,<filer2:port2>

```

* Master-Slave mode for filers with different stores.

```
filer1(leveldb) --> filer2(elastic search)

# start filer2 as this. 
weed filer -peers=<filer1:port1>

```

# How is it implemented?

Each filer has a local meta data change log. When starting with `-peers` setting, each filer will subscribe to meta data changes from its peers and apply to local filer store.

Each filer store will auto generate a unique `filer.store.id`. So for shared filer stores, such as mysql/postgres/redis, there is no need to setup peers because the `filer.store.id` will be the same.

The subscription will also periodically checkpoint the subscription progress, so the subscription can resume if either filer is restarted.

It is actually OK if you need to change filer IP or port. The replication can still resume as long as the filer store has the same content.

# Limitation

Multiple filers with local leveldb filer stores can work well with the `-peers` configured. However, this layout does not work well with `weed filer.sync` cross data center replication as of now. This is because currently `weed filer.sync` use `filer.store.id` to identify data that needs to be replicated. Having multiple `filer.store.id` will confuse the `weed filer.sync`.
