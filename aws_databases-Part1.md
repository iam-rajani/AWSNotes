### RELATIONAL DATABASE
- RDS is not a database , it is an amazon service used to run a database , where we can pick a database engine.(MySQL<Postgresql,..)
- Relational databases use a **rigid schema** that organizes collections of data into tables with rows and columns, where relationships exist between different tables.
- They use structured query language, or SQL, to manage and query data. 

===================================================================================
### Amazon RDS 
- A managed relational database service that handles routine database tasks such as
    - backups
    - patching
    - hardware provisioning
- Amazon RDS supports :
    - multiple database instance class types that optimize for performance, memory and I/O
    - Multi-AZ deployment and automated backups
    - security features including network isolation, encryption in transit, and encryption at rest

### Amazon RDS supports different database engines, including
- Amazon Aurora
-  MySQL
-  PostgreSQL
-  Microsoft SQL Server
-  MariaDB
-  Oracle Database.

### Use cases
web applications, enterprise workloads, and product inventories for e-commerce platforms.

### Amazon Aurora
- A managed relational database designed to help reduce unnecessary I/O operations.
- replicates data across multiple Availability Zones for enhanced durability and fault tolerance
- The Aurora distributed storage architecture offers up to five times the throughput of standard MySQL while maintaining compatibility.
- It was specifically designed to handle high transaction workloads by distributing I/O across multiple storage nodes.
- use cases ->> gaming applications, media and content management, and real-time analytics.
====================================================================================================================

### NO SQL DATABASE
- NoSQL databases use **flexible data schemas** for storing and retrieving many different types of information
- non-relational databases
- Instead of row and column relationships, NoSQL databases build a structure for the data that they contain using key-value pairs instead.
- With key-value pairs, data is organized into items identified by unique keys.

### AMAZON DYNAMODB
- Fully managed NoSQL database service that provides fast and predictable performance for both document and key-value data structures
- DynamoDB **seamlessly scales** alongside your data without impacting performance
- Includes built-in security features for enhanced protection, and automatically spreads your data across multiple servers to handle your workload.
- Practical use cases for DynamoDB are gaming platforms, financial service applications, and mobile applications with global user bases.

*************************************************************************************

**Auto scaling with provisioned capacity ** ---> DynamoDB can automatically adjust capacity in response to actual traffic patterns.
- This keeps application performance consistent during unpredictable peaks in traffic, while optimizing costs during slower periods.
