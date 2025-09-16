### AWS STORAGE
AWS provides many solutions for storing, accessing, managing, and backing up your data in the cloud. These virtual storage systems
eliminate the need for physical hardware in your data center while offering the flexibility to scale as your needs change. 
AWS offers three distinct types of cloud storage to meet diverse requirements and application needs:
1. block storage
2. object storage
3. file storage.

### Block storage
Block storage provides persistent, low-latency block-level storage volumes that attach to EC2 instances like physical hard drives.
1. **Amazon EC2 instance store** --> an unmanaged non-persistent high perfomance block storage directly attached to EC2 instances for temporary data.
2. **Amazon Elastic Block Store**--> managed  persistent block storage volume for EC2 instances offering various types of different workloads.

### Object storage
Object storage is a data storage architecture that manages data as objects in a flat address space.It offers unlimited scalability so you can store vast amounts of unstructured data without worrying about capacity constraints.
Object storage provides enhanced metadata capabilities to provide more efficient data management, search, and analytics across massive datasets.
1. **Amazon Simple Storage Service (S3)** --> A fully managed scalable object storage service for storing and retrieving any amount of data from anywhere.

### File storage
AWS file storage services provide shared file systems accessible over networks, so multiple users and applications can access the same data simultaneously.
They offer scalability and flexibility so you can expand storage capacity as needs grow without managing physical infrastructure.
1. **Amazon Elastic File System (EFS)** --> A fully managed, scalable NFS file system for use with AWS Cloud services and on-premises resources.
2. **Amazon FSx** --> A fully managed file storage services for popular file systems like windows, Lustre, NetApp ONTAP
 
### Additional storage services
1. **AWS Storage Gateway** --> A fully managed, hybrid-cloud storage service that provides on-premises access to virtually unlimited cloud storage.

2. **AWS Elastic Disaster Recovery** --> A fully managed service that streamlines the recovery of your physical, virtual, and cloud-based servers into AWS.
========================================================================================
- Amazon S3 excels at scalable object storage for web assets backups and more.
- Amazon EBS provides block level storage needed for EC2 instances and databases.
- Amazon EFS offers managed shared file systems from workloads that require rapid simultaneous access to files.

