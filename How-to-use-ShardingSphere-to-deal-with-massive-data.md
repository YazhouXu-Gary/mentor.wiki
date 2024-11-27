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



