Is it too much a dream to have something similar to [inotify](https://man7.org/linux/man-pages/man7/inotify.7.html) in a distributed file system? Not really!

Actually SeaweedFS can give you more!

# Example

Here is an example, in Java:

https://github.com/chrislusf/seaweedfs/blob/master/other/java/examples/src/main/java/com/seaweedfs/examples/WatchFiles.java

To subscribe the meta data changes:
| Parameter   | Meaning | 
| -- | -- |
| prefix | A path prefix. Watch any directory or file with this path prefix |
| clientName | A client name, just for logging |
| sinceNs |  A timestamp in nano seconds. Watch changes from this timestamp. You can rewind the time. |

Basically there are four types of events to handle:
| Type   | Directory | NewEntry | OldEntry | NewParentPath |
| -------| -------| -------| -------| -------|
| Create | exists | exists | null | equal to Directory |
| Update | exists | exists | exists | equal to Directory |
| Delete | exists | null | exists | equal to Directory |
| Rename | exists | exists | exists | not equal to Directory |

# Other Languages

This is based on Filer gRPC API. You should be able to easily implement it in your own language.

https://github.com/chrislusf/seaweedfs/blob/master/weed/pb/filer.proto#L52

# Possible Use Cases

This is basically stream processing or event processing for files. The possible use cases are all up to your imagination.

* Detect new image or video files. Add versions with different resolutions.
* A **distributed configuration distribution**: stores configuration files under a folder. Detect the configuration changes and reload. 
* A **job queue**: upload files to a folder, and processing new files as soon as possible, and delete the processed files.
* Do-it-yourself **Data Replication or Backup**.
* **Batch processing**: streaming data is cool, but sometimes batching is more efficient. To combine streaming and batching, you can put one batch of new data as a file and trigger the batch processing on that file.
* Folder size statistics and monitoring.
