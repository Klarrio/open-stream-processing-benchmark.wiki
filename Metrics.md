
**REWRITE BECAUSE A LOT OF COPIED TEXT IN HERE**

# Latency

Latency is the time it takes to process an event. It is the time the event spends in the framework. We measure latency by subtracting the Kafka timestamps of the input and output event.

# Throughput
The throughput is the amount of messages that are processed by the framework in an interval of one second. In this benchmark, we compute the amount of output messages that were published to Kafka by the framework.

# CPU Utilization

We use Cadvisor for scraping CPU metrics of the containers. First of all, we scrape the total CPU usage. Additionally, we look at the part of this that was spent in user space or system space. To get an idea of the wait times, we compute CPU IO wait by subtracting the user and system usage from the total usage.



what we have:
- CPU load total from Cadvisor:
- system CPU: kernel space programs
- **system load average** (javaLangCpu in the metrics files): Load is simply a count of the number of processes using or waiting for the CPU at a single point in time.For a single-CPU system, if the load is less than 1, that means on average, every process that needed the CPU could use it immediately without being blocked. Conversely, if the load is greater than 1, that means on average, there were processes ready to run, but could not due to CPUs being unavailable. For a multi-processor system, the load number must be interpreted together with the number of CPUs. For example, if the system has 4 CPUs, then there would be contention if the load is greater than 4.  
loadvg = tasks running + tasks waiting (for cores) + tasks blocked. (https://estl.tech/cpu-usage-vs-load-ecca22287b21)
The system load average is the sum of the number of runnable entities
     * queued to the {@linkplain #getAvailableProcessors available processors}
     * and the number of runnable entities running on the available processors
     * averaged over a period of time.


     https://github.com/google/cadvisor/blob/ac63c56b6be017d23affe5b1409f2703921cb16a/info/v1/container.go#L345
     io_wait_time
     io_time

     https://db-blog.web.cern.ch/blog/luca-canali/2017-09-performance-analysis-cpu-intensive-workload-apache-spark


cadvisor: total, user, system, load-average, run_time
jmx: systemloadaverage, system



# Memory

The JMX exporter scrapes memory metrics of the running JVMs.

- total memory usage of container
- heap
- off heap:
for RocksDB
- memory pools: eden, survivor, old gen
- swap: if it doesn't fit in memory it is swapped to the swap space which is on disk
https://scoutapm.com/blog/understanding-page-faults-and-memory-swap-in-outs-when-should-you-worry
- cache: f.e. rocksdb uses cache for its page cache that avoids having to go to filesystem to read a values (http://cidrdb.org/cidr2017/papers/p82-dong-cidr17.pdf) -> off-heap -> in cadvisor as cache (https://github.com/google/cadvisor/blob/ac63c56b6be017d23affe5b1409f2703921cb16a/info/v1/container.go#L377)
https://www.dignited.com/56059/hard-disk-cache/
- rss

- usage:  https://www.linuxatemyram.com/

- mapped files:



memory bandwidth


https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-swap-volumes.html is Swap memory used on our instances?

major page faults


https://tldp.org/HOWTO/Unix-and-Internet-Fundamentals-HOWTO/

Flink:
https://flink.apache.org/news/2019/02/25/monitoring-best-practices.html (at the end)
Heap, NonHeap, Direct & Mapped memory for JobManagers and TaskManagers.
Direct vs mapped: https://stackoverflow.com/questions/15657837/what-is-mapped-buffer-pool-direct-buffer-pool-and-how-to-increase-their-size

A direct buffer is a chunk of memory typically used to interface Java to the OS I/O subsystems, for example as a place where the OS writes data as it receives it from a socket or disk, and from which Java can read directly.

Sharing the buffer with the OS is much more efficient than the original approach of copying data from the OS into Java's memory model, which then makes the data subject to Garbage Collection and inefficiencies such as the re-copying of data as it migrates from eden -> survivor -> tenured -> to the permanent generation.
I read somewhere Flink doesn't use mapped....
**Key metrics**:

| Metrics | Scope | Description |
| -------- | -------------- | --------- |
|	Status.JVM.Memory.NonHeap.Committed |	job-/taskmanager 	| The amount of non-heap memory guaranteed to be available to the JVM (in bytes). |
|	Status.JVM.Memory.Heap.Used  |		job-/taskmanager 	 |	The amount of heap memory currently used (in bytes). |
|	Status.JVM.Memory.Heap.Committed  |		job-/taskmanager  |		The amount of heap memory guaranteed to be available to the JVM (in bytes). |
|	Status.JVM.Memory.Direct.MemoryUsed  |		job-/taskmanager  |		The amount of memory used by the JVM for the direct buffer pool (in bytes). |
|	Status.JVM.Memory.Mapped.MemoryUsed  |		job-/taskmanager  |		The amount of memory used by the JVM for the mapped buffer pool (in bytes). |


# Garbage collection
We use JMX to export metrics from the master and slave JVMs of the clusters. These metrics are scraped by the JMX exporter which publishes them to Kafka. To monitor the garbage collection (GC) activities, We collect for the G1 Young Generation and G1 Old Generation algorithms:
- Total collection time: approximate accumulated collection elapsed time
- Total collection count: total number of collections that have occurred
- Memory before and after collection for each memory pool (Eden, Survivor and Old Gen)
- Duration of the last collection

We use these metrics to diagnose memory pressure.

# Network

We monitor the load on the network of both the Docker containers and the EC2 instances. For the EC2 instances, we export the network load metrics from CloudWatch. For each of the Docker containers, we collect the following metrics with Cadvisor:
- Bytes transmitted
- Bytes received
- Received packages dropped (RxDropped): If this happens, this can be an indication of network congestion
- Transmitted packages dropped (TxDropped): If this happens, this can be an indication of network congestion

# Disk and filesystem

disk IO time
disk IO wait time -> important!!
==> in Cadvisor disk IO is actually block IO...
block IO -> if you do not pass the filesystem to write your data but write it straight as blocks onto disk. If you write files, the filesystem translates them into blocks

filesystem IO -> a subset of the disk IO. If files are written to disk into the filesystem. Filesystem is a layer on top of the disk.
- Usage OK
// Number of bytes that is consumed by the container on this filesystem.
- IoTime
// Number of milliseconds spent doing I/Os
// This field increases so long as field 9 is nonzero.
- WeightedIoTime
// weighted number of milliseconds spent doing I/Os
// This field is incremented at each I/O start, I/O completion, I/O
// merge, or read of these stats by the number of I/Os in progress
// (field 9) times the number of milliseconds spent doing I/O since the
// last update of this field.  This can provide an easy measure of both
// I/O completion time and the backlog that may be accumulating.
- WriteTime
- ReadTime

# Kafka

# HDFS



# References
## Tooling
- https://github.com/google/cadvisor
- https://openjdk.java.net/groups/jmx/

## Monitoring
- https://db-blog.web.cern.ch/blog/luca-canali/2017-09-performance-analysis-cpu-intensive-workload-apache-spark
- https://flink.apache.org/news/2019/02/25/monitoring-best-practices.html

## CPU
- https://estl.tech/cpu-usage-vs-load-ecca22287b21

## Memory
- https://www.linuxatemyram.com/
- https://flink.apache.org/news/2015/09/16/off-heap-memory.html
- https://www.alibabacloud.com/blog/operating-principle-and-implementation-of-flink-memory-management_65292
