# Welcome to the SeaweedFS wiki!

Here is the white paper for [SeaweedFS Architecture.pdf](SeaweedFS_Architecture.pdf)

![SeaweedFS Architecture](https://raw.githubusercontent.com/chrislusf/seaweedfs/master/note/SeaweedFS_Architecture.png)

# Make Cloud Storage Cheaper and Faster!

To minimize cost and latency, you can mount your cloud data to a folder with [[SeaweedFS Cloud Cache|Cloud Cache Architecture]].

For normal computers, Google or Dropbox drive can be mounted as a network folder. The remote files are cached to local disks and automatically synchronized with the cloud. So it is fast to access. Similarly, [[SeaweedFS Cloud Cache|Cloud Cache Architecture]] can mount cloud storage as a special folder. The cloud files can be cached to the local cluster and automatically synchronized with the cloud.

|    | SeaweedFS Cloud Cache | Google / Dropbox Drive |
| -- | -- | -- |
| Cache To        | Local Cluster | Local Disk |
| Speed        | Fast | Fast |
| Data Read  | Download Once | Download Once |
| Data Write  | Async Write Back | Async Write Back |
| Management  | Selectively Cache/Uncache | N/A |

* Read and write with local network speed. 
* Asynchronously propagate local updates to the cloud storage.

Works well with existing cloud files and cloud ecosystems.

![SeaweedFS Remote Storage](https://raw.githubusercontent.com/chrislusf/seaweedfs/master/note/SeaweedFS_RemoteMount.png)

