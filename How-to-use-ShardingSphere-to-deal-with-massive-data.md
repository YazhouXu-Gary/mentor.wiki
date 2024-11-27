This article mainly introduces the application of shardingsphere from the perspective of practical coding, and strives to give readers a quick and intuitive understanding of the application of shardingsphere. For its architecture and design details, please refer to the official documentation（[Apache ShardingSphere Document](https://shardingsphere.apache.org/document/current/en/overview/)）.
***
### Why do we need data sharding?
High-throughput Internet application, such as Amazon, generates massive amounts of data every day. As a system designer you need to solve the problem of how to store and use data reliably and efficiently. Although you can expand through database hardware upgrades or business splitting, you may still face a situation where a single data table exceeds hundreds of millions. For many relational databases, when the number of records exceeds a certain range, the B+ tree index depth increases, and query performance will significantly decrease. In addition, there will always be a bottleneck in the single-machine disk IO throughput. At this time, relying solely on vertical expansion can no longer meet the needs. You need to adopt reasonable technical solutions to achieve horizontal expansion of the database and disperse the data to different machines.
### Advantages and Disadvantages with data sharding
Generally speaking, if your system does not need to process such a large amount of data, a single centralized database solution can perfectly meet the requirements without introducing unnecessary complexity. Of course, you can also directly use some distributed databases such as CockroachDB,TiDB or OceanBase etc. Here we only discuss the use of data sharding solution.

**Pros**
* Increase the scalability of data storage
* Increased data throughput and performance
* Relatively friendly to developers, no need to worry about the details of data sharding processing

**Cons**
* Database decentralization adds complexities such as distributed transactions
* Some complex queries require special optimization, otherwise performance may be seriously affected
### Using ShardingSphere as middleware
In this case, we use the Apache ShardingSphere as the middle layer to hide the details of data sharding. For Java programmers, you can continue to use your familiar persistence frameworks transparently, such as JPA/Hibernate, MyBatis, JDBCTemplate etc. Data requests will be automatically distributed to different data shards according to the configured routing algorithm, and the data results will automatically undergo necessary merge processing, as shown in the figure below.
![diagram_00](https://github.com/user-attachments/assets/a882d677-d891-44fa-90e0-03baf9cca9bc)
As shown above, the input of the middleware is the SQL statement from the persistence layer (Logical SQL). It will first perform syntax and semantic analysis. Depending on the algorithm in the configuration, the output may be one or more actual SQL statements. These statements will be routed to different data shards for execution, and the final execution results will be merged and returned to the caller. After introducing these basic concepts, let's take a look at how to use it to help us perform simple data sharding processing.