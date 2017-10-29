Welcome to the SimpleApp wiki!

You can build the project using `sbt package` or use the jar in target/scala-2.11 with `spark-submit` to run the application.

This project is a line-by-line from spark 2.2.0 [quickstart](https://spark.apache.org/docs/latest/quick-start.html).

> # Your directory layout should look like this
> $ find .
> .
> ./build.sbt
> ./src
> ./src/main
> ./src/main/scala
> ./src/main/scala/SimpleApp.scala

> # Package a jar containing your application
> $ sbt package
> ...
> [info] Packaging {..}/{..}/target/scala-2.11/simple-project_2.11-1.0.jar

> # Use spark-submit to run your application
> $ YOUR_SPARK_HOME/bin/spark-submit \
>   --class "SimpleApp" \
>   --master local[4] \
>   target/scala-2.11/simple-project_2.11-1.0.jar
> ...
> Lines with a: 46, Lines with b: 23




`ab@ab-MacBookPro:~/IdeaProjects/SimpleApp$ /home/ab/Downloads/spark-2.2.0-bin-hadoop2.7/bin/spark-submit   --class "SimpleApp"   --master local[4]   ./target/scala-2.11/simpleapp_2.11-0.1.jar 
Using Spark's default log4j profile: org/apache/spark/log4j-defaults.properties
17/10/30 03:16:56 INFO SparkContext: Running Spark version 2.2.0
17/10/30 03:16:56 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
17/10/30 03:16:57 WARN Utils: Your hostname, ab-MacBookPro resolves to a loopback address: 127.0.1.1; using 10.0.0.2 instead (on interface wlan0)
17/10/30 03:16:57 WARN Utils: Set SPARK_LOCAL_IP if you need to bind to another address
17/10/30 03:16:57 INFO SparkContext: Submitted application: Simple Application
17/10/30 03:16:57 INFO SecurityManager: Changing view acls to: ab
17/10/30 03:16:57 INFO SecurityManager: Changing modify acls to: ab
17/10/30 03:16:57 INFO SecurityManager: Changing view acls groups to: 
17/10/30 03:16:57 INFO SecurityManager: Changing modify acls groups to: 
17/10/30 03:16:57 INFO SecurityManager: SecurityManager: authentication disabled; ui acls disabled; users  with view permissions: Set(ab); groups with view permissions: Set(); users  with modify permissions: Set(ab); groups with modify permissions: Set()
17/10/30 03:16:57 INFO Utils: Successfully started service 'sparkDriver' on port 34511.
17/10/30 03:16:57 INFO SparkEnv: Registering MapOutputTracker
17/10/30 03:16:57 INFO SparkEnv: Registering BlockManagerMaster
17/10/30 03:16:57 INFO BlockManagerMasterEndpoint: Using org.apache.spark.storage.DefaultTopologyMapper for getting topology information
17/10/30 03:16:57 INFO BlockManagerMasterEndpoint: BlockManagerMasterEndpoint up
17/10/30 03:16:57 INFO DiskBlockManager: Created local directory at /tmp/blockmgr-8605994c-29f9-4923-848f-cba7a02fd883
17/10/30 03:16:57 INFO MemoryStore: MemoryStore started with capacity 366.3 MB
17/10/30 03:16:57 INFO SparkEnv: Registering OutputCommitCoordinator
17/10/30 03:16:57 INFO Utils: Successfully started service 'SparkUI' on port 4040.
17/10/30 03:16:57 INFO SparkUI: Bound SparkUI to 0.0.0.0, and started at http://10.0.0.2:4040
17/10/30 03:16:57 INFO SparkContext: Added JAR file:/home/ab/IdeaProjects/SimpleApp/./target/scala-2.11/simpleapp_2.11-0.1.jar at spark://10.0.0.2:34511/jars/simpleapp_2.11-0.1.jar with timestamp 1509313617863
17/10/30 03:16:57 INFO Executor: Starting executor ID driver on host localhost
17/10/30 03:16:58 INFO Utils: Successfully started service 'org.apache.spark.network.netty.NettyBlockTransferService' on port 41585.
17/10/30 03:16:58 INFO NettyBlockTransferService: Server created on 10.0.0.2:41585
17/10/30 03:16:58 INFO BlockManager: Using org.apache.spark.storage.RandomBlockReplicationPolicy for block replication policy
17/10/30 03:16:58 INFO BlockManagerMaster: Registering BlockManager BlockManagerId(driver, 10.0.0.2, 41585, None)
17/10/30 03:16:58 INFO BlockManagerMasterEndpoint: Registering block manager 10.0.0.2:41585 with 366.3 MB RAM, BlockManagerId(driver, 10.0.0.2, 41585, None)
17/10/30 03:16:58 INFO BlockManagerMaster: Registered BlockManager BlockManagerId(driver, 10.0.0.2, 41585, None)
17/10/30 03:16:58 INFO BlockManager: Initialized BlockManager: BlockManagerId(driver, 10.0.0.2, 41585, None)
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_0 stored as values in memory (estimated size 236.5 KB, free 366.1 MB)
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_0_piece0 stored as bytes in memory (estimated size 22.9 KB, free 366.0 MB)
17/10/30 03:16:59 INFO BlockManagerInfo: Added broadcast_0_piece0 in memory on 10.0.0.2:41585 (size: 22.9 KB, free: 366.3 MB)
17/10/30 03:16:59 INFO SparkContext: Created broadcast 0 from textFile at SimpleApp.scala:10
17/10/30 03:16:59 INFO FileInputFormat: Total input paths to process : 1
17/10/30 03:16:59 INFO SparkContext: Starting job: count at SimpleApp.scala:11
17/10/30 03:16:59 INFO DAGScheduler: Got job 0 (count at SimpleApp.scala:11) with 2 output partitions
17/10/30 03:16:59 INFO DAGScheduler: Final stage: ResultStage 0 (count at SimpleApp.scala:11)
17/10/30 03:16:59 INFO DAGScheduler: Parents of final stage: List()
17/10/30 03:16:59 INFO DAGScheduler: Missing parents: List()
17/10/30 03:16:59 INFO DAGScheduler: Submitting ResultStage 0 (MapPartitionsRDD[2] at filter at SimpleApp.scala:11), which has no missing parents
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_1 stored as values in memory (estimated size 3.3 KB, free 366.0 MB)
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_1_piece0 stored as bytes in memory (estimated size 2009.0 B, free 366.0 MB)
17/10/30 03:16:59 INFO BlockManagerInfo: Added broadcast_1_piece0 in memory on 10.0.0.2:41585 (size: 2009.0 B, free: 366.3 MB)
17/10/30 03:16:59 INFO SparkContext: Created broadcast 1 from broadcast at DAGScheduler.scala:1006
17/10/30 03:16:59 INFO DAGScheduler: Submitting 2 missing tasks from ResultStage 0 (MapPartitionsRDD[2] at filter at SimpleApp.scala:11) (first 15 tasks are for partitions Vector(0, 1))
17/10/30 03:16:59 INFO TaskSchedulerImpl: Adding task set 0.0 with 2 tasks
17/10/30 03:16:59 INFO TaskSetManager: Starting task 0.0 in stage 0.0 (TID 0, localhost, executor driver, partition 0, PROCESS_LOCAL, 4878 bytes)
17/10/30 03:16:59 INFO TaskSetManager: Starting task 1.0 in stage 0.0 (TID 1, localhost, executor driver, partition 1, PROCESS_LOCAL, 4878 bytes)
17/10/30 03:16:59 INFO Executor: Running task 0.0 in stage 0.0 (TID 0)
17/10/30 03:16:59 INFO Executor: Running task 1.0 in stage 0.0 (TID 1)
17/10/30 03:16:59 INFO Executor: Fetching spark://10.0.0.2:34511/jars/simpleapp_2.11-0.1.jar with timestamp 1509313617863
17/10/30 03:16:59 INFO TransportClientFactory: Successfully created connection to /10.0.0.2:34511 after 20 ms (0 ms spent in bootstraps)
17/10/30 03:16:59 INFO Utils: Fetching spark://10.0.0.2:34511/jars/simpleapp_2.11-0.1.jar to /tmp/spark-99c31e83-d12d-495f-9887-3872c8927cfb/userFiles-f87c7d30-5b29-4938-8716-127b8b28b3b4/fetchFileTemp7909411710250541643.tmp
17/10/30 03:16:59 INFO Executor: Adding file:/tmp/spark-99c31e83-d12d-495f-9887-3872c8927cfb/userFiles-f87c7d30-5b29-4938-8716-127b8b28b3b4/simpleapp_2.11-0.1.jar to class loader
17/10/30 03:16:59 INFO HadoopRDD: Input split: file:/home/ab/Downloads/spark-2.2.0-bin-hadoop2.7/README.md:0+1904
17/10/30 03:16:59 INFO HadoopRDD: Input split: file:/home/ab/Downloads/spark-2.2.0-bin-hadoop2.7/README.md:1904+1905
17/10/30 03:16:59 INFO MemoryStore: Block rdd_1_1 stored as values in memory (estimated size 5.4 KB, free 366.0 MB)
17/10/30 03:16:59 INFO BlockManagerInfo: Added rdd_1_1 in memory on 10.0.0.2:41585 (size: 5.4 KB, free: 366.3 MB)
17/10/30 03:16:59 INFO MemoryStore: Block rdd_1_0 stored as values in memory (estimated size 5.9 KB, free 366.0 MB)
17/10/30 03:16:59 INFO BlockManagerInfo: Added rdd_1_0 in memory on 10.0.0.2:41585 (size: 5.9 KB, free: 366.3 MB)
17/10/30 03:16:59 INFO Executor: Finished task 0.0 in stage 0.0 (TID 0). 1572 bytes result sent to driver
17/10/30 03:16:59 INFO Executor: Finished task 1.0 in stage 0.0 (TID 1). 1572 bytes result sent to driver
17/10/30 03:16:59 INFO TaskSetManager: Finished task 1.0 in stage 0.0 (TID 1) in 260 ms on localhost (executor driver) (1/2)
17/10/30 03:16:59 INFO TaskSetManager: Finished task 0.0 in stage 0.0 (TID 0) in 284 ms on localhost (executor driver) (2/2)
17/10/30 03:16:59 INFO TaskSchedulerImpl: Removed TaskSet 0.0, whose tasks have all completed, from pool 
17/10/30 03:16:59 INFO DAGScheduler: ResultStage 0 (count at SimpleApp.scala:11) finished in 0.308 s
17/10/30 03:16:59 INFO DAGScheduler: Job 0 finished: count at SimpleApp.scala:11, took 0.438731 s
17/10/30 03:16:59 INFO SparkContext: Starting job: count at SimpleApp.scala:12
17/10/30 03:16:59 INFO DAGScheduler: Got job 1 (count at SimpleApp.scala:12) with 2 output partitions
17/10/30 03:16:59 INFO DAGScheduler: Final stage: ResultStage 1 (count at SimpleApp.scala:12)
17/10/30 03:16:59 INFO DAGScheduler: Parents of final stage: List()
17/10/30 03:16:59 INFO DAGScheduler: Missing parents: List()
17/10/30 03:16:59 INFO DAGScheduler: Submitting ResultStage 1 (MapPartitionsRDD[3] at filter at SimpleApp.scala:12), which has no missing parents
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_2 stored as values in memory (estimated size 3.3 KB, free 366.0 MB)
17/10/30 03:16:59 INFO MemoryStore: Block broadcast_2_piece0 stored as bytes in memory (estimated size 2011.0 B, free 366.0 MB)
17/10/30 03:16:59 INFO BlockManagerInfo: Added broadcast_2_piece0 in memory on 10.0.0.2:41585 (size: 2011.0 B, free: 366.3 MB)
17/10/30 03:16:59 INFO SparkContext: Created broadcast 2 from broadcast at DAGScheduler.scala:1006
17/10/30 03:16:59 INFO DAGScheduler: Submitting 2 missing tasks from ResultStage 1 (MapPartitionsRDD[3] at filter at SimpleApp.scala:12) (first 15 tasks are for partitions Vector(0, 1))
17/10/30 03:16:59 INFO TaskSchedulerImpl: Adding task set 1.0 with 2 tasks
17/10/30 03:16:59 INFO TaskSetManager: Starting task 0.0 in stage 1.0 (TID 2, localhost, executor driver, partition 0, PROCESS_LOCAL, 4878 bytes)
17/10/30 03:16:59 INFO TaskSetManager: Starting task 1.0 in stage 1.0 (TID 3, localhost, executor driver, partition 1, PROCESS_LOCAL, 4878 bytes)
17/10/30 03:16:59 INFO Executor: Running task 0.0 in stage 1.0 (TID 2)
17/10/30 03:16:59 INFO Executor: Running task 1.0 in stage 1.0 (TID 3)
17/10/30 03:16:59 INFO BlockManager: Found block rdd_1_1 locally
17/10/30 03:16:59 INFO BlockManager: Found block rdd_1_0 locally
17/10/30 03:16:59 INFO Executor: Finished task 0.0 in stage 1.0 (TID 2). 832 bytes result sent to driver
17/10/30 03:16:59 INFO Executor: Finished task 1.0 in stage 1.0 (TID 3). 832 bytes result sent to driver
17/10/30 03:16:59 INFO TaskSetManager: Finished task 0.0 in stage 1.0 (TID 2) in 17 ms on localhost (executor driver) (1/2)
17/10/30 03:16:59 INFO TaskSetManager: Finished task 1.0 in stage 1.0 (TID 3) in 16 ms on localhost (executor driver) (2/2)
17/10/30 03:16:59 INFO TaskSchedulerImpl: Removed TaskSet 1.0, whose tasks have all completed, from pool 
17/10/30 03:16:59 INFO DAGScheduler: ResultStage 1 (count at SimpleApp.scala:12) finished in 0.020 s
17/10/30 03:16:59 INFO DAGScheduler: Job 1 finished: count at SimpleApp.scala:12, took 0.041241 s
Lines with a: 61, Lines with b: 30
17/10/30 03:16:59 INFO SparkUI: Stopped Spark web UI at http://10.0.0.2:4040
17/10/30 03:16:59 INFO MapOutputTrackerMasterEndpoint: MapOutputTrackerMasterEndpoint stopped!
17/10/30 03:16:59 INFO MemoryStore: MemoryStore cleared
17/10/30 03:16:59 INFO BlockManager: BlockManager stopped
17/10/30 03:16:59 INFO BlockManagerMaster: BlockManagerMaster stopped
17/10/30 03:16:59 INFO OutputCommitCoordinator$OutputCommitCoordinatorEndpoint: OutputCommitCoordinator stopped!
17/10/30 03:16:59 INFO SparkContext: Successfully stopped SparkContext
17/10/30 03:16:59 INFO ShutdownHookManager: Shutdown hook called
17/10/30 03:16:59 INFO ShutdownHookManager: Deleting directory /tmp/spark-99c31e83-d12d-495f-9887-3872c8927cfb
`