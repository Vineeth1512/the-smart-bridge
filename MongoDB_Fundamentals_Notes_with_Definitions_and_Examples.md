# MongoDB Fundamentals --- Notes with Simple Definitions and Examples

**Lessons covered:** Database Fundamentals · The Document Model ·
Distributed Database Architecture

These notes keep the simple definitions used while learning, followed by
examples to help you understand and revise each topic.

------------------------------------------------------------------------

# Lesson 1: Database Fundamentals

## 1. What is Data?

**Data is information that an application collects, stores, and uses.**

Examples: - Customer name: Rahul - Age: 25 - Product name: Laptop -
Order amount: ₹50,000

## 2. What is a Database?

**A database is an organized place where we store data so that we can
easily access, manage, update, and delete it whenever needed.**

Example: Think about a shopping application like Amazon.

It stores: - User details - Product information - Customer orders -
Payment details - Delivery information

All this information is stored in databases.

## 3. What is DBMS?

**DBMS (Database Management System) is software that helps us
communicate with and manage a database.**

It allows us to perform CRUD operations.

  Operation   Meaning                  Example
  ----------- ------------------------ -------------------------
  Create      Add new data             Register a new user
  Read        Retrieve existing data   Display user details
  Update      Modify existing data     Change a user's address
  Delete      Remove existing data     Delete a user record

Other responsibilities of a DBMS: - Security - User permissions - Data
management - Backup and recovery - Data integrity

**Example:** When you register on a website: 1. You enter your details
on the frontend. 2. The frontend sends the details to the backend. 3.
The backend communicates with the DBMS. 4. The DBMS manages storing the
details in the database.

## 4. Frontend, Backend and Database

-   **Frontend:** The part of an application that users see and interact
    with.
-   **Backend:** The part that handles application logic and processes
    requests.
-   **Database:** The place where application data is stored.

Example: When you log in to a shopping website, the frontend collects
your email and password, the backend processes the login request, and
the database is used to retrieve the relevant user information.

## 5. Types of Databases

There are two major categories: SQL and NoSQL.

### SQL Database

**SQL databases store data in tables made up of rows and columns.**

Example:

    ID Name      Age
  ---- ------- -----
     1 Rahul      25
     2 Ravi       28

Examples of SQL databases: - MySQL - PostgreSQL - Oracle - Microsoft SQL
Server

Key points: - Stores data in tables. - Uses rows and columns. - Usually
has a predefined schema. - Uses SQL (Structured Query Language) to
communicate with the database.

### NoSQL Database

**NoSQL databases store data in different formats instead of traditional
tables.**

NoSQL means **Not Only SQL**.

Four common types:

  Type        Definition                               Example
  ----------- ---------------------------------------- -----------
  Key-Value   Stores data as key-value pairs           Redis
  Document    Stores data as JSON-like documents       MongoDB
  Graph       Stores data as nodes and relationships   Neo4j
  Column      Organizes data using column families     Cassandra

Example of a key-value pair:

``` text
"userName" : "Rahul"
"age"      : 25
```

Example of a document:

``` javascript
{
  name: "Rahul",
  age: 25,
  city: "Hyderabad"
}
```

### SQL vs NoSQL

  -----------------------------------------------------------------------
  SQL                                 NoSQL
  ----------------------------------- -----------------------------------
  Stores data in tables               Stores data using different models

  Uses rows and columns               May use documents, key-value pairs,
                                      graphs or columns

  Usually has a predefined schema     Often supports a flexible schema

  Commonly uses joins for related     Can use embedded documents or
  tables                              references
  -----------------------------------------------------------------------

## 6. What is a Schema?

**A schema means a set of rules that defines how data should be stored
and organized in a database.**

Example: In a student database: - Name should be a string. - Age should
be a number. - Email should follow a valid format.

These rules help maintain correct and consistent data.

## 7. What is Data Modeling?

**Data modeling means planning how data is organized and how different
pieces of data are connected to each other.**

Example: In a college management system: - One student can enroll in
multiple courses. - One course can have multiple students.

We define these relationships while designing the database.

**Simple difference:**

  -----------------------------------------------------------------------
  Schema                              Data Modeling
  ----------------------------------- -----------------------------------
  Defines rules for data              Defines data organization and
                                      relationships

  Focuses on structure and            Focuses on entities and how they
  constraints                         connect
  -----------------------------------------------------------------------

## 8. Types of Data

There are three major types of data.

### A. Structured Data

**Structured data is data that is highly organized and usually stored in
tables with rows and columns.**

Examples: - Student records - Employee details - Bank transactions

``` text
ID    Name     Age
1     Rahul    25
2     Ravi     28
```

### B. Semi-Structured Data

**Semi-structured data is data that has some organization but does not
follow a strict table structure.**

Examples: - JSON - XML

``` javascript
{
  name: "Rahul",
  age: 25,
  skills: ["React", "Node.js"]
}
```

### C. Unstructured Data

**Unstructured data is data that does not follow a predefined structure
or format.**

Examples: - Images - Videos - Audio files - PDF documents - Text
documents

### Lesson 1 --- Quick Revision

  -----------------------------------------------------------------------
  Topic                               Simple definition
  ----------------------------------- -----------------------------------
  Data                                Information collected and used by
                                      an application

  Database                            Organized place to store data

  DBMS                                Software used to manage a database

  CRUD                                Create, Read, Update and Delete

  SQL                                 Database model that stores data in
                                      tables

  NoSQL                               Databases that use other data
                                      models

  Schema                              Rules that define how data is
                                      stored

  Data Modeling                       Planning data organization and
                                      relationships

  Structured Data                     Data in a fixed, organized format

  Semi-Structured Data                Data with some organization but no
                                      rigid table format

  Unstructured Data                   Data without a predefined structure
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Lesson 2: The MongoDB Document Model

## 1. What is the Document Model?

**The Document Model is the way MongoDB stores data in the form of
documents instead of traditional SQL tables.**

MongoDB stores documents in a JSON-like format called BSON.

Example:

``` javascript
{
  _id: 101,
  name: "Rahul",
  age: 25,
  city: "Hyderabad"
}
```

Here, all the user's information is stored together in one document.

## 2. Storage vs Compute

This concept explains how SQL and NoSQL databases organize data and the
trade-offs involved.

### SQL Database

-   Stores data in separate tables.
-   Avoids unnecessary duplicate data.
-   Uses relationships and JOIN operations to combine data.
-   Joins can require additional processing.

Example: Instead of storing a vendor's address in every order, SQL can
store vendor details in a separate table and use a `VendorID` to refer
to that vendor.

### NoSQL Database (MongoDB)

-   Can store related data together in documents.
-   Allows some duplication when useful.
-   Can reduce the need for joins for common access patterns.
-   Supports flexible data structures.

Example: An order document can contain the customer's order details and
its items together.

  SQL                               MongoDB
  --------------------------------- ----------------------------------
  Stores data in tables             Stores data in documents
  Often uses joins                  Can embed related data
  Usually avoids repeated data      Allows controlled duplication
  Usually has a predefined schema   Has a flexible schema by default

## 3. What is Polymorphic Data?

**Polymorphic data means storing documents with different structures or
fields in the same collection.**

Example --- first document:

``` javascript
{
  name: "Rahul",
  age: 25
}
```

Second document:

``` javascript
{
  name: "Ravi",
  age: 28,
  city: "Hyderabad",
  skills: ["React", "Node.js"]
}
```

Notice that both documents have different fields, but they can exist in
the same collection.

Why is it useful? - Flexible data storage. - Easy to add new fields. -
No need to update every existing document when a new field is
introduced. - Useful when application requirements change.

## 4. MongoDB Hierarchy

MongoDB is organized using the following concepts:

``` text
Cluster
  |
 Nodes
  |
Database
  |
Collection
  |
Documents
  |
Fields and Values
```

  Term         Simple definition
  ------------ ----------------------------------------------------------
  Cluster      Database deployment or group of database resources/nodes
  Node         An individual server in the deployment
  Database     Contains collections
  Collection   Group of documents
  Document     Contains fields and values

Example:

``` text
college (Database)
   |
   |-- students (Collection)
   |      |-- Student document 1
   |      |-- Student document 2
   |
   |-- teachers (Collection)
          |-- Teacher document 1
          |-- Teacher document 2
```

## 5. What is a MongoDB Document?

**A document is a record in MongoDB that stores data as field-value
pairs.**

Example:

``` javascript
{
  "_id": ObjectId("65a123456789abcdef123456"),
  "user_id": "Sean",
  "age": 29,
  "status": "Active"
}
```

  Element     Meaning
  ----------- ----------------------
  `{ }`       Defines the document
  `_id`       Unique identifier
  `user_id`   Field name
  `"Sean"`    String value
  `29`        Number value
  `,`         Separates fields

## 6. What is `_id`?

**The `_id` field is a unique identifier for each document in a MongoDB
collection. It works like a primary key in SQL.**

Important points: - Every document has an `_id`. - MongoDB automatically
generates an ObjectId if you do not provide an `_id`. - You can also
provide your own `_id`. - Its value must be unique within the
collection. - It cannot be changed after the document is inserted.

Example:

``` javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  name: "Rahul"
}
```

## 7. What is a Collection?

**A collection is a group of related documents in MongoDB.**

Example: A database named `college` may contain: - `students`
collection - `teachers` collection - `courses` collection

The `students` collection can contain many student documents.

## 8. MongoDB Golden Rule

> **Data that is accessed together should be stored together.**

This means if two pieces of information are frequently needed together,
consider storing them in the same document.

Example --- an order with its products:

``` javascript
{
  orderId: 101,
  customerName: "Rahul",
  products: [
    {
      name: "Laptop",
      price: 50000
    },
    {
      name: "Mouse",
      price: 500
    }
  ]
}
```

Here, order details and product details are stored together because they
are commonly accessed together.

**Note:** Related data can also be stored separately and connected using
references. Choose embedding or referencing based on how the application
reads and updates the data.

### Lesson 2 --- Quick Revision

  Topic              Simple definition
  ------------------ ----------------------------------------------------------
  Document Model     Stores data in JSON-like documents
  BSON               Binary representation of JSON with additional data types
  Polymorphic Data   Different document structures in one collection
  `_id`              Unique identifier for a document
  Collection         Group of documents
  Database           Group of collections
  Golden Rule        Store data together when it is accessed together

------------------------------------------------------------------------

# Lesson 3: Distributed Database Architecture

## 1. What is Distributed Database Architecture?

**A distributed database is a database where data is stored and managed
across multiple servers (machines/nodes) instead of depending on only
one server.**

Why do we need it?

Imagine you are running an e-commerce application with millions of
users.

If all users access one server: - The server may become overloaded. -
Application performance may become slow. - If the server crashes, the
database may become unavailable.

To solve these problems, distributed architecture can spread workload
and provide redundancy.

Main benefits: - Better scalability. - Workload distribution. - High
availability. - Resilience to certain server failures.

## 2. What is Scaling?

**Scaling means increasing or decreasing database resources based on
application requirements.**

Example: Your shopping application normally has 5,000 users per day.
During a festival sale, users increase to 10,000. Your database may need
additional resources to handle the increased traffic.

There are two types of scaling.

### A. Vertical Scaling (Scaling Up)

**Vertical scaling means increasing the hardware capacity of a single
server.**

Examples: - Increase RAM from 8 GB to 32 GB. - Upgrade the CPU. -
Increase storage capacity.

Real-time example: Instead of using two computers, upgrade one computer
with a more powerful processor and more RAM.

Advantages: - Simple to implement. - No need to distribute data across
servers.

Disadvantages: - Hardware upgrades can be expensive. - There is a limit
to how powerful one server can become. - A single server can remain a
point of failure.

### B. Horizontal Scaling (Scaling Out)

**Horizontal scaling means adding multiple servers and distributing the
database workload across them.**

Real-time example: Instead of upgrading one computer, use four computers
to share the workload.

Advantages: - Can handle larger workloads. - Supports growth by adding
servers. - Distributes work across multiple machines.

Disadvantages: - More complex to manage. - Requires proper data and
workload distribution. - Communication between servers adds complexity.

### Vertical vs Horizontal Scaling

  Vertical Scaling               Horizontal Scaling
  ------------------------------ ----------------------------------
  Adds resources to one server   Adds multiple servers
  Also called scaling up         Also called scaling out
  One machine is upgraded        Workload/data can be distributed
  Has hardware limits            Can expand by adding nodes

## 3. What is Sharding?

**Sharding is a technique of horizontally distributing data across
multiple servers.**

Each server stores a portion of the data, called a shard.

Example: Imagine a customer database with millions of records. Instead
of storing every record on one server, the application distributes
different records across multiple shards.

``` text
Customer Data
      |
   Sharding
   /   |   \
Shard 1 Shard 2 Shard 3
```

Benefits: - Distributes data across servers. - Helps support large
datasets. - Can distribute database workload.

## 4. What is Cloud Provisioning?

**Cloud provisioning means allocating computing resources from a cloud
provider whenever required.**

Resources can include: - CPU - RAM - Storage - Network resources

Examples of cloud platforms: - AWS - Microsoft Azure - Google Cloud

Real-time example: Your shopping application normally needs two servers.
During a festival sale, traffic increases, so you can provision more
cloud resources. When demand decreases, you can reduce them.

**MongoDB Atlas** is MongoDB's managed cloud database service.

## 5. What is Replication?

**Replication means maintaining multiple copies of the same data across
multiple database servers (nodes).**

Why do we need replication?

Imagine you are using a banking application. Your account information is
stored in a database. Suddenly, the main database server crashes.

Replication helps because other nodes maintain copies of the data and
may continue serving the application.

Benefits: - Improves availability. - Provides redundancy. - Helps the
database recover from certain node failures.

## 6. What is a Replica Set?

**A Replica Set is a group of MongoDB nodes that maintain the same
dataset.**

A common setup uses three voting members.

There are two main node roles:

### Primary Node

-   Handles write operations.
-   Records changes in its operation log.
-   Replicates changes to secondary nodes.

### Secondary Node

-   Replicates data from the primary.
-   Maintains a copy of the data.
-   Can serve reads when configured and requested.

Example:

``` text
             Replica Set
                  |
             Primary Node
              /        \
       Secondary     Secondary
          Node          Node
```

### What happens if the Primary node crashes?

The remaining eligible voting members can elect a new Primary node. This
process is called **automatic failover**.

## 7. What are Write Concern and Read Concern?

These settings control the guarantees MongoDB provides for read and
write operations.

### Write Concern

**Write Concern defines how many members must acknowledge a write
operation before MongoDB considers it successful.**

Example:

``` javascript
{ w: "majority" }
```

This requests acknowledgement from a majority of the replica set's
voting members.

### Read Concern

**Read Concern defines the consistency and isolation properties of the
data returned by a read operation.**

Simple difference:

  Write Concern                    Read Concern
  -------------------------------- -------------------------------
  Controls write acknowledgement   Controls read data guarantees
  Focuses on writing data          Focuses on reading data

## 8. What is CAP Theorem?

**CAP Theorem explains three important properties of distributed
databases: Consistency, Availability and Partition Tolerance.**

### C --- Consistency

**Consistency means successful reads return data according to the
system's chosen consistency guarantee.**

Example: If a bank balance is updated, a read with an appropriate
consistency guarantee should return the updated balance.

### A --- Availability

**Availability means every request to a non-failing node receives a
response, even if that response may not contain the latest data.**

Example: An application continues responding to users even when some
database nodes cannot communicate.

### P --- Partition Tolerance

**Partition Tolerance means the system can handle network communication
failures between database nodes.**

Example: Three database servers are running in different locations.
Suddenly, the network connection between two locations breaks. The
system must handle this failure.

**Important CAP rule:** When a network partition occurs, a distributed
system must make a trade-off between consistency and availability for
the affected operations. It cannot fully guarantee both during that
partition while also tolerating it.

### Lesson 3 --- Quick Revision

  Topic                  Simple definition
  ---------------------- ---------------------------------------------------
  Distributed Database   Database spread across multiple servers
  Scaling                Increasing or decreasing resources
  Vertical Scaling       Increasing resources on one server
  Horizontal Scaling     Adding more servers
  Sharding               Distributing portions of data across servers
  Cloud Provisioning     Allocating cloud resources
  Replication            Maintaining multiple copies of data
  Replica Set            Group of nodes maintaining the same data
  Primary Node           Handles writes
  Secondary Node         Replicates data from the primary
  Write Concern          Controls write acknowledgement
  Read Concern           Controls read consistency guarantees
  CAP Theorem            Consistency, Availability and Partition Tolerance

------------------------------------------------------------------------

# Final Revision --- All Three Lessons

  -----------------------------------------------------------------------
  Concept                             Remember this definition
  ----------------------------------- -----------------------------------
  Database                            Organized place to store data

  DBMS                                Software used to manage a database

  CRUD                                Create, Read, Update, Delete

  SQL                                 Stores data in relational tables

  NoSQL                               Uses data models beyond traditional
                                      relational tables

  Schema                              Rules for storing and organizing
                                      data

  Data Modeling                       Planning data organization and
                                      relationships

  Structured Data                     Data in a fixed format

  Semi-Structured Data                Data with some organization but no
                                      rigid table format

  Unstructured Data                   Data without a predefined structure

  Document Model                      Stores data as documents

  BSON                                Binary representation of JSON with
                                      extra data types

  Document                            A record containing fields and
                                      values

  Collection                          Group of documents

  `_id`                               Unique document identifier

  Polymorphic Data                    Different document structures in
                                      one collection

  Scaling                             Adjusting resources to handle
                                      demand

  Sharding                            Distributing portions of data
                                      across servers

  Replication                         Keeping copies of data on multiple
                                      nodes

  Replica Set                         Group of MongoDB nodes maintaining
                                      the same data

  CAP                                 Consistency, Availability,
                                      Partition Tolerance
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Interview Practice Questions

## Database Fundamentals

1.  What is a database?
2.  What is DBMS?
3.  What are CRUD operations?
4.  What is the difference between SQL and NoSQL?
5.  What is a schema?
6.  What is data modeling?
7.  What are structured, semi-structured and unstructured data?

## MongoDB Document Model

1.  What is the document model?
2.  What is BSON?
3.  What is the difference between a document and a collection?
4.  What is the purpose of `_id`?
5.  What is polymorphic data?
6.  What is embedding?
7.  What is MongoDB's golden rule?

## Distributed Architecture

1.  What is distributed database architecture?
2.  What is scaling?
3.  Explain vertical and horizontal scaling.
4.  What is sharding?
5.  What is replication?
6.  What is a replica set?
7.  What happens if a primary node fails?
8.  What are Read Concern and Write Concern?
9.  Explain the CAP theorem.

------------------------------------------------------------------------

**Next lesson:** MongoDB Atlas --- create a cloud database cluster,
configure database access, and connect it to MongoDB Compass and a
Node.js/Express application.
