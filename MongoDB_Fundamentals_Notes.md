# MongoDB Fundamentals --- Learning Notes

> **Study guide:** Database Fundamentals · Document Model · Distributed
> Database Architecture\
> **Goal:** Understand the concepts in simple words, with practical
> examples and interview-ready definitions.

------------------------------------------------------------------------

## Learning Roadmap

  -----------------------------------------------------------------------
  Lesson                  Topic                   What you learned
  ----------------------- ----------------------- -----------------------
  01                      Database Fundamentals   Databases, DBMS, SQL vs
                                                  NoSQL, schemas and data
                                                  types

  02                      The Document Model      Documents, collections,
                                                  flexible structure and
                                                  MongoDB hierarchy

  03                      Distributed             Scaling, sharding,
                          Architecture            cloud provisioning,
                                                  replication and CAP
                                                  theorem
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 01. Database Fundamentals

## 1.1 What is data?

**Data** is information that an application collects, stores, and uses.

Examples: - Customer names and email addresses - Product details and
prices - Orders and payment records - Photos, videos and documents

## 1.2 What is a database?

A **database** is an organized place to store data so that it can be
accessed, managed, updated and deleted when needed.

**Example --- shopping application:** A shopping app stores customer
details, products, orders, payments and delivery information in
databases.

## 1.3 What is a DBMS?

**DBMS (Database Management System)** is software used to communicate
with and manage a database.

It helps applications: - Store and retrieve data - Update and delete
data - Manage users and permissions - Protect data and maintain its
integrity - Create backups and recover data

### CRUD operations

CRUD describes the four basic operations performed on data.

  Operation   Meaning                Example
  ----------- ---------------------- -----------------------
  Create      Add new data           Register a customer
  Read        Retrieve data          View customer details
  Update      Change existing data   Update an address
  Delete      Remove data            Delete a record

## 1.4 Frontend, backend and database

A typical web application works like this:

1.  The **frontend** displays the page, forms and buttons.
2.  The user performs an action, such as registering.
3.  The **backend** receives and processes the request.
4.  The backend communicates with the **database**.
5.  The database operation is completed and a response is sent back.

> **Remember:** The frontend is what the user interacts with. The
> backend handles application logic. The database stores the
> application's data.

## 1.5 Types of databases: SQL and NoSQL

### SQL databases

SQL databases are relational databases. They organize data into **tables
containing rows and columns**.

Example:

    ID Name      Age
  ---- ------- -----
     1 Rahul      25
     2 Ravi       28

Common examples: MySQL, PostgreSQL, Microsoft SQL Server and Oracle
Database.

Typical characteristics: - Tables with rows and columns - Relationships
between tables - Structured schema - SQL (Structured Query Language) for
querying data

### NoSQL databases

NoSQL means **"Not Only SQL."** These databases use data models other
than the traditional relational table model.

Common NoSQL types:

  Type          How it stores data                  Example
  ------------- ----------------------------------- -----------
  Key-value     Key paired with a value             Redis
  Document      JSON-like documents                 MongoDB
  Graph         Nodes and relationships             Neo4j
  Wide-column   Data organized by column families   Cassandra

### SQL vs NoSQL

  -----------------------------------------------------------------------
  SQL                                 NoSQL
  ----------------------------------- -----------------------------------
  Usually stores data in tables       Uses different models, such as
                                      documents or key-value pairs

  Often uses a predefined schema      Often supports a flexible schema

  Relationships and joins are common  Embedding or references can
                                      represent relationships

  Useful for structured, relational   Useful for varied data structures
  data                                and flexible requirements
  -----------------------------------------------------------------------

> **Important:** NoSQL does not mean "no relationships." NoSQL databases
> can represent relationships using embedded data or references.

## 1.6 What is a schema?

A **schema** is a set of rules that defines how data is structured and
what values are allowed.

Example: In a student record: - `name` should contain text. - `age`
should contain a number. - `email` should follow an expected email
format.

A schema helps maintain consistent and valid data.

## 1.7 What is data modeling?

**Data modeling** is the process of planning how data is organized and
how different pieces of data relate to each other.

Example: - A customer can place many orders. - An order can contain many
products.

Think of data modeling as a **blueprint** for organizing the database.

  -----------------------------------------------------------------------
  Schema                              Data modeling
  ----------------------------------- -----------------------------------
  Defines structure and rules         Plans entities and their
                                      relationships

  Focuses on fields, types and        Focuses on how data is organized
  constraints                         and connected
  -----------------------------------------------------------------------

## 1.8 Types of data

  -----------------------------------------------------------------------
  Data type               Simple meaning          Examples
  ----------------------- ----------------------- -----------------------
  Structured              Follows a fixed,        Spreadsheet rows, bank
                          organized format        transactions

  Semi-structured         Has some organization   JSON, XML
                          but no rigid table      
                          structure               

  Unstructured            Does not follow a       Images, videos, audio,
                          predefined data         PDFs
                          structure               
  -----------------------------------------------------------------------

### Lesson 01 --- Quick revision

-   A database stores organized information.
-   A DBMS is software used to manage a database.
-   CRUD means Create, Read, Update and Delete.
-   SQL databases organize data in tables.
-   NoSQL databases use models such as documents, key-value, graph and
    wide-column.
-   A schema defines data rules; data modeling plans data organization
    and relationships.
-   Data can be structured, semi-structured or unstructured.

------------------------------------------------------------------------

# 02. The MongoDB Document Model

## 2.1 What is the document model?

The **document model** stores data as documents rather than traditional
relational tables.

MongoDB stores documents in **BSON**, a binary representation of JSON
that supports additional data types.

Example document:

``` javascript
{
  _id: 101,
  name: "Rahul",
  age: 25,
  city: "Hyderabad"
}
```

The fields describing one user are kept together in a single document.

## 2.2 SQL storage vs document storage

Traditional relational databases often split related information across
tables to reduce repeated data. When information from multiple tables is
needed together, the database may use joins.

A document database can keep information that is commonly accessed
together inside one document. This can reduce the need for joins in
those access patterns.

  -----------------------------------------------------------------------
  Relational approach                 Document approach
  ----------------------------------- -----------------------------------
  Data is often split across related  Related data can be embedded in a
  tables                              document

  Joins are commonly used             Embedded data can be read together

  Normalization helps reduce          Some controlled duplication may
  duplication                         simplify reads

  Schema is usually predefined        Schema is flexible by default
  -----------------------------------------------------------------------

**Key idea:** Database design involves trade-offs. Embedding everything
is not always best; very large or frequently changing related data may
be better stored separately and referenced.

## 2.3 What is polymorphic data?

**Polymorphic data** means documents in the same collection can have
different fields or structures.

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

Both documents can belong to the same collection, even though the second
document has extra fields.

**Why is this useful?** - New fields can be added when application
requirements change. - Existing documents do not all need to be updated
just because a new field is introduced. - Different kinds of records can
be represented flexibly.

> MongoDB is flexible by default, but schema validation can be added
> when an application needs rules for fields and values.

## 2.4 MongoDB hierarchy

A useful high-level view of MongoDB's organization is:

``` text
Deployment / Cluster
        |
       Node
        |
    Database
        |
   Collection
        |
    Document
        |
   Fields and values
```

  -----------------------------------------------------------------------
  Term                                Simple meaning
  ----------------------------------- -----------------------------------
  Cluster / deployment                MongoDB database infrastructure;
                                      may contain multiple nodes

  Node                                A server participating in the
                                      deployment

  Database                            Holds collections

  Collection                          A group of documents

  Document                            A record made up of fields and
                                      values

  Field                               A named piece of information, such
                                      as `name` or `age`
  -----------------------------------------------------------------------

**Example:**

``` text
college (database)
 ├── students (collection)
 │    ├── { name: "Rahul", age: 25 }
 │    └── { name: "Ravi", age: 28 }
 └── teachers (collection)
      └── { name: "Anita", subject: "Maths" }
```

## 2.5 Understanding a MongoDB document

``` javascript
{
  _id: ObjectId("65a123456789abcdef123456"),
  user_id: "Sean",
  age: 29,
  status: "Active"
}
```

  Part        Meaning
  ----------- ------------------------------------
  `{ }`       Encloses the document
  `_id`       Unique identifier for the document
  `user_id`   Field name
  `"Sean"`    String value
  `29`        Numeric value
  `,`         Separates field-value pairs

### What is `_id`?

-   Every MongoDB document has an `_id` field.
-   It uniquely identifies a document within its collection.
-   MongoDB automatically creates an ObjectId when an `_id` is not
    supplied.
-   You can provide your own `_id` value.
-   The `_id` value is immutable after the document is inserted.

## 2.6 What is a collection?

A **collection** is a group of documents, usually representing a similar
type of information.

Example: A `college` database might contain: - `students` - `teachers` -
`courses`

A collection does not require every document to have exactly the same
fields unless validation rules enforce that.

## 2.7 MongoDB's golden rule

> **Data that is accessed together should be stored together.**

Example --- an order document with its items embedded:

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

The order and its product details are stored together because the
application may commonly display them together.

### Lesson 02 --- Quick revision

-   MongoDB uses a document model.
-   MongoDB stores documents in BSON format.
-   A collection contains documents.
-   Documents in one collection can have different fields.
-   `_id` uniquely identifies a document within its collection.
-   Related data can be embedded or referenced.
-   Store data together when it is commonly accessed together, while
    considering document size and update patterns.

------------------------------------------------------------------------

# 03. Distributed Database Architecture

## 3.1 What is distributed database architecture?

A **distributed database** stores and manages data across multiple
servers or nodes instead of relying on only one server.

Why is it useful? - Supports growing numbers of users and operations. -
Can distribute workload. - Can improve availability. - Can help a system
continue after certain server failures.

**Example:** An online shopping application may experience a large
increase in traffic during a festival sale. Multiple database servers
can help handle the workload.

## 3.2 What is scaling?

**Scaling** means increasing or decreasing the computing resources
available to a database to match demand.

There are two main approaches.

### A. Vertical scaling (scale up)

Vertical scaling means increasing the resources of one server.

Examples: - Increase RAM from 8 GB to 32 GB. - Upgrade the CPU. - Add
more storage.

``` text
Before:                 After:

  Server                 Bigger server
  8 GB RAM               32 GB RAM
  Basic CPU              Faster CPU
```

Advantages: - Relatively simple to manage. - Does not require
distributing data across multiple machines.

Limitations: - A single server has a hardware limit. - Powerful hardware
can be expensive. - The server can remain a single point of failure if
no redundancy exists.

### B. Horizontal scaling (scale out)

Horizontal scaling means adding more servers and distributing work or
data across them.

``` text
          Application
               |
       Distributed database
          /     |     \
      Node 1  Node 2  Node 3
```

Advantages: - Can handle increasing workloads by adding nodes. - Work or
data can be distributed. - Can support large-scale applications.

Limitations: - More complex to design and operate. - Data distribution
and communication between nodes must be managed.

### Vertical vs horizontal scaling

  Vertical scaling              Horizontal scaling
  ----------------------------- --------------------------------------
  Add resources to one server   Add more servers
  Also called scale up          Also called scale out
  Has a machine-level limit     Can expand by adding nodes
  Often simpler to manage       Requires distributed-system planning

## 3.3 What is sharding?

**Sharding is a way to horizontally distribute data across multiple
servers.**

Each server stores a portion of the data, called a shard.

Example: Imagine a customer database with millions of records. Instead
of storing every record on one server, the system distributes records
across multiple shards.

``` text
Customer data
      |
  Sharding
   /  |  \
Shard 1  Shard 2  Shard 3
```

**Remember:** Sharding distributes different portions of data.
Replication, explained next, keeps copies of the same data.

## 3.4 What is cloud provisioning?

**Cloud provisioning means allocating computing resources from a cloud
provider.**

Resources can include: - CPU - Memory (RAM) - Storage - Networking

Cloud platforms include AWS, Microsoft Azure and Google Cloud.

Example: An application may use more cloud resources during a busy sales
period and reduce them when demand falls, depending on its configuration
and provider.

MongoDB Atlas is MongoDB's managed cloud database service.

## 3.5 What is replication?

**Replication means keeping copies of the same data on multiple database
nodes and synchronizing changes between them.**

Why is replication useful? - Improves data availability. - Provides
redundancy. - Helps the system recover from certain node failures.

### What is a replica set?

A **replica set** is a group of MongoDB nodes that maintain the same
data.

A common production setup uses three voting members.

``` text
              Replica Set
                   |
             Primary Node
              /        \
      Secondary       Secondary
         Node             Node
```

### Primary node

-   Receives write operations.
-   Records changes in its operation log.
-   Replicates changes to secondary nodes.

### Secondary node

-   Copies changes from the primary.
-   Maintains a replica of the data.
-   Can serve reads when configured and requested appropriately.

### What happens if the primary node fails?

The remaining eligible voting members can hold an election and choose a
new primary. This is called **automatic failover**.

## 3.6 Sharding vs replication

These concepts are different and important.

  -----------------------------------------------------------------------
  Sharding                            Replication
  ----------------------------------- -----------------------------------
  Distributes different portions of   Maintains copies of the same data
  data                                

  Helps distribute storage and        Helps improve availability and
  workload                            redundancy

  Uses multiple shards                Uses replica-set members

  Focuses on distributing data        Focuses on keeping redundant copies
  -----------------------------------------------------------------------

## 3.7 What are Write Concern and Read Concern?

These settings control the guarantees MongoDB provides for write and
read operations.

### Write Concern

**Write Concern specifies the acknowledgement MongoDB requires before
considering a write successful.**

Example:

``` javascript
{ w: "majority" }
```

This requests acknowledgement from a majority of the replica set's
voting members.

### Read Concern

**Read Concern specifies the consistency and isolation properties of the
data returned by a read operation.**

Simple difference:

  -----------------------------------------------------------------------
  Write concern                       Read concern
  ----------------------------------- -----------------------------------
  Controls write acknowledgement      Controls read guarantees

  Defines when a write is             Defines what consistency level a
  acknowledged                        read requests
  -----------------------------------------------------------------------

## 3.8 What is the CAP theorem?

The CAP theorem describes three properties of distributed data systems:

  -----------------------------------------------------------------------
  Letter                  Term                    Simple meaning
  ----------------------- ----------------------- -----------------------
  C                       Consistency             Reads receive data that
                                                  satisfies the chosen
                                                  consistency guarantee

  A                       Availability            Every request to a
                                                  non-failing node
                                                  receives a response

  P                       Partition tolerance     The system can continue
                                                  operating despite
                                                  network communication
                                                  failures
  -----------------------------------------------------------------------

### Understanding each property

**1. Consistency**

Successful reads return data according to the system's chosen
consistency guarantee.

Example: A banking application needs reliable account-balance
information.

**2. Availability**

The system responds to requests, even if it cannot always return the
latest data.

**3. Partition tolerance**

The system can handle network communication failures between nodes.

### Important CAP rule

When a network partition occurs, a distributed system must make a
trade-off between consistency and availability for the affected
operations. It cannot guarantee both fully during that partition while
also tolerating it.

> **Interview point:** CAP does not mean that a database permanently
> chooses only two properties. The trade-off becomes important when a
> network partition occurs.

### Lesson 03 --- Quick revision

-   Distributed architecture uses multiple nodes.
-   Scaling adjusts database resources.
-   Vertical scaling upgrades one server.
-   Horizontal scaling adds servers.
-   Sharding distributes portions of data across servers.
-   Replication maintains copies of data across nodes.
-   A replica set contains a primary and secondary members.
-   Write Concern controls write acknowledgement.
-   Read Concern controls read consistency guarantees.
-   CAP stands for Consistency, Availability and Partition Tolerance.

------------------------------------------------------------------------

# 04. Important Concepts to Compare

These comparisons are useful for revision and interviews.

  -----------------------------------------------------------------------
  Concepts                            Main difference
  ----------------------------------- -----------------------------------
  Database vs DBMS                    Database stores data; DBMS manages
                                      it

  SQL vs NoSQL                        Relational tables vs other data
                                      models

  Schema vs data model                Rules and structure vs organization
                                      and relationships

  Structured vs semi-structured       Fixed format vs partial/flexible
                                      organization

  Document vs collection              One record vs group of records

  Vertical vs horizontal scaling      Upgrade one server vs add servers

  Sharding vs replication             Different portions of data vs
                                      copies of the same data

  Primary vs secondary                Handles writes vs replicates
                                      primary's data

  Read concern vs write concern       Read guarantees vs write
                                      acknowledgement
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 05. Interview Practice Questions

Try answering these questions in your own words before checking other
learning material.

## Database fundamentals

1.  What is a database?
2.  What is DBMS?
3.  What are CRUD operations?
4.  What is the difference between SQL and NoSQL?
5.  What is a database schema?
6.  What is data modeling?
7.  What are structured, semi-structured and unstructured data?

## MongoDB document model

1.  What is the document model?
2.  What is BSON?
3.  What is the difference between a document and a collection?
4.  What is the purpose of `_id`?
5.  What is polymorphic data?
6.  What is embedding?
7.  What is MongoDB's golden rule?

## Distributed architecture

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

# 06. Final One-Minute Revision

Remember these points:

1.  **Database:** Organized place to store data.
2.  **DBMS:** Software that manages a database.
3.  **CRUD:** Create, Read, Update and Delete.
4.  **SQL:** Stores relational data in tables.
5.  **NoSQL:** Supports different data models, including documents.
6.  **Schema:** Rules that define data structure.
7.  **Document:** A record containing fields and values.
8.  **Collection:** A group of documents.
9.  **BSON:** Binary representation of JSON with additional data types.
10. **Scaling:** Adjusting resources to handle demand.
11. **Sharding:** Distributing portions of data across servers.
12. **Replication:** Keeping copies of data on multiple nodes.
13. **Replica Set:** A group of MongoDB nodes maintaining the same data.
14. **CAP:** Consistency, Availability and Partition Tolerance.

------------------------------------------------------------------------

## Suggested Next Lesson

**MongoDB Atlas --- Cloud Database Setup**

Topics to learn next: - What is MongoDB Atlas? - Local MongoDB vs
MongoDB Atlas - Creating an Atlas account - Creating a cluster -
Database users and network access - Connecting MongoDB Atlas with
MongoDB Compass - Connecting Atlas with a Node.js and Express backend

------------------------------------------------------------------------

*End of notes --- MongoDB Fundamentals (Lessons 01--03).*
