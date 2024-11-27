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
![diagram01](https://github.com/user-attachments/assets/512cee23-cbd5-4f3c-a2fd-b4c358cb5855)
As shown above, the input of the middleware is the SQL statement from the persistence layer (Logical SQL). It will first perform syntax and semantic analysis. Depending on the algorithm in the configuration, the output may be one or more actual SQL statements. These statements will be routed to different data shards for execution, and the final execution results will be merged and returned to the caller. After introducing these basic concepts, let's take a look at how to use it to help us perform simple data sharding processing.
### Set up your sandbox
**Dependencies**

If you are using Maven, simply add the following ShardingSphere package. ShardingSphere also provides a SpringBoot starter, here we directly use shardingsphere-jdbc-core artifact directly to keep it clean. Note: snakeyaml of version 1.33 is used here to avoid transitive compatibility issue. 

![Screenshot 2024-11-27 115736](https://github.com/user-attachments/assets/4d135642-65db-48be-b42f-640a7a4982f3)

Besides, you also need to add database connector dependency. For MySQL, add mysql-connector-j in your pom file.

![Screenshot 2024-11-27 121507](https://github.com/user-attachments/assets/dbe5277f-de42-4bda-bb2e-0ced500c2176)

**InnoDB Cluster**

If you adopt the strategy of sharding databases and tables at the same time, you need at least two data nodes. You can configure replica nodes for each master node to increase availability. ShardingSphere also supports read and write separation, which can effectively improve system read throughput. We directly use InnoDB cluster in the example, which brings high availability and fail over capabilities. Compared with NDB Cluster, InnoDB Cluster uses the Paxos algorithm to achieve final consistency, which is more lightweight and may be a good choice for applications that require strict cost control. Please refer to the official document [MySQL InnoDB Cluster](https://dev.mysql.com/doc/mysql-shell/8.4/en/mysql-innodb-cluster.html) to build 2 InnoDB clusters.
### Setup ShardingSphere
**Configure Data Source**

ShardingSphere JDBC can be configured as a DataSource for use in applications. If you need to use JPA or other frameworks, you can reference this data source without modifying existing code. Configure the data source in SpingBoot as follows
![Screenshot 2024-11-27 131548](https://github.com/user-attachments/assets/e65d8291-33b9-4c33-9cb8-d128dd212530)

**Configure Data Sharding**

The sharding-dev.yaml file in Data Source URL configuration contains all the configurations of Data Sharding. Let’s take a look at what it contains. The following part specify the running mode of ShardingSphere JDBC which is 'Standalone' here. Besides, it also has memory and cluster modes available. Cluster mode needs a distributed registry set up like Zookeeper, Etcd etc.

![Screenshot 2024-11-27 133214](https://github.com/user-attachments/assets/d3bfbf04-112c-408e-86b8-7d1775ab83b6)

Then config connection parameters for all your data nodes, the following is an example:
![Screenshot 2024-11-27 134214](https://github.com/user-attachments/assets/ca77054e-3448-4099-a7b8-1a3818457f10)

Now we need to set up the routing algorithm at both database and table level. First, config at database level as following. It simply specifies the routing algorithm for data shards. The name of the data shard has a fixed prefix plus the modulo value of the user_id hash value.

![Screenshot 2024-11-27 134744](https://github.com/user-attachments/assets/5216bbd5-0fe5-49c0-8cf4-25a50b208335)
![Screenshot 2024-11-27 135021](https://github.com/user-attachments/assets/39f2d2f7-1756-46b8-b3f4-aaf52212e66f)
