### In-Memory Caching Services
In-memory caching services are optimized to provide sub-millisecond latency for read and write operations.
- An in-memory cache is a high-speed storage layer that temporarily stores frequently accessed data in a computer's main memory, or RAM.
- Retrieving data from RAM provides extremely fast processing and retrieval speeds, often hundreds or thousands of times faster than traditional disk-based storage systems.
- In-memory caches are ideal for storing
      - session data 
      - API responses
      - database query results
      - other information that applications require repeatedly.
============================================================================

### Amazon ElastiCache
- Fully managed in-memory caching service that was built to help reduce the complexity of administering in-memory caching systems3
- ElastiCache addresses performance bottlenecks by caching frequently accessed data in memory, to reduce the load on primary databases and improve response times.
- Practical use cases for ElastiCache are
   - session data management
   - database query enhancement
   - gaming leaderboards
===========================================================================

### Amazon DocumentDB
- Amazon DocumentDB (with MongoDB compatibility) is fully managed service designed to handle semistructured data, which is information that doesn't conform to rigid relational schemas. 
- Amazon DocumentDB is a MongoDB-compatible database, so it manages JSON-like documents with dynamic schemas.
- Practical use cases for Amazon DocumentDB are
   - content management systems,
   - catalog and inventory management,
   - user profile and personalization systems.

### AWS Backup
- AWS Backup streamlines data protection across various AWS resources and on-premises deployments by providing a single dashboard for monitoring and managing backups.
- Practical use cases for AWS Backup are
   - centralized disaster recovery,
   - consistent backup policies for compliance requirements,
   - consolidating multiple backup processes through a single interface.
 
### Amazon Neptune
- Neptune is a fully managed, purpose-built graph database service that manages highly connected data sets, like those used in social networking applications.
- Practical use cases for Amazon Neptune are
     - social network user connection mapping
     - fraud detection systems
     - search and recommendation systems.
