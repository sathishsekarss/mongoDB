# MongoDB – Notes

## What is MongoDB?

**MongoDB** is a NoSQL database.  
It stores data in **JSON-like format (BSON)** instead of using traditional table-based layouts like relational databases such as:

- Microsoft SQL Server  
- MySQL  
- PostgreSQL  

MongoDB does not use rows and columns like relational databases.

MongoDB is a **document-based database**.

---

## What is a NoSQL Database?

A **NoSQL database** stores data in formats other than tabular relationships.

Unlike relational databases:
- Data is **not stored in tables**
- Data is stored as **key-value pairs**
- It can also be stored as **documents, graphs, or wide-column stores**

MongoDB specifically uses the **document model**.

---

## Why is MongoDB Used?

MongoDB is popular because it is:

- Open-source  
- Easy to use  
- Highly flexible  
- Schema-less (Flexible schema)  
- High performance  
- Advanced security  
- Powerful query language  
- Reliable indexing  
- Horizontally scalable  

---

## Accessing MongoDB from Command Prompt

To access MongoDB from the command line:

```bash
mongosh
```

Steps:
1. Make sure MongoDB Shell is installed.
2. Open Command Prompt (or Terminal).
3. Type `mongosh`
4. The MongoDB shell will start.

---

## Important MongoDB Software Tools

There are four important tools in MongoDB:

### 1️⃣ Mongo Shell (`mongosh`)
- Command-line interface
- Execute MongoDB commands directly

### 2️⃣ MongoDB Compass
- GUI tool
- Create, view, and modify data visually

### 3️⃣ MongoDB Drivers
- Connect MongoDB with programming languages
- Available for Java, Python, Node.js, C#, etc.

### 4️⃣ MongoDB Atlas
- Cloud-based MongoDB service
- Fully managed online database platform

---

## MongoDB vs SQL Database (Conceptual Difference)

| SQL Database | MongoDB |
|-------------|----------|
| Tables | Collections |
| Rows | Documents |
| Columns | Fields |
| Fixed Schema | Flexible Schema |
| Structured Data | Semi-structured Data (JSON/BSON) |

---

## How to interact with MongoDB ?
We can interact with mongoDB through mongo shell, compass, MongoDB Atlas.  To interact with a programming language mongoDB also provides different drivers along with documentation on how to use it.


## Mongo Shell
Type mongosh in the shell to invoke the mongo shell terminal.  There you can use mongoDB commands to interact and modify the database.

## Mongo Compass
Mongo Compass is a GUI interface to interact with the database.  In Mongo compass you can manually add and delete database collections through GUI interface.

## MongoDB Atlas
A cloud-based MongoDB service that allows you to interact with your database through a web interface.j
You can connect via API, CLI, or any of the official drivers.
MongoDB commands are pretty much very easy to understand if you have basic knowledge about javascript and Json format.

MongoDB commands are pretty much very easy to understand if you have basic knowledge about javascript and Json format.

The below table shows the list of mongoDB commands that we can use in a database

1. Basic commands

mongosh
To start mongoDB shell in terminal

show dbs
To show available databases in the system

use databaseName
To use a available database in the system

show collections
To show a list of collections available inside a database


## Mongo DB Connection string
We use the connection string url to connect to mongodb server.  We can use the connection string inside java code and other frameworks to connect to the mongo db server.

## SSL/TSL in mongodb connection string
Instead of using username and password, we can use the ssl or tls certificate to connect to mongo db server.
ssl or tls can be enabled by adding it to the end of the connection string.

## indexing in mongodb
Indexing in MongoDB is a way to speed up reads by storing a sorted subset of a collection's fields in a separate B-tree data structure with pointers back to the original documents. Think of it like the index at the back of a book: instead of scanning every document (COLLSCAN), MongoDB jumps straight to matching records.

## replica vs sharding in database
A shard splits your data into smaller chunks across nodes to scale storage and writes, while a replica copies the same data across nodes to boost read throughput and fault tolerance.

## what is aggregation in mongodb ?
Aggregation in MongoDB is a data-processing mechanism that filters, groups, transforms, and computes values across documents on the server before returning results. Think of it as MongoDB's counterpart to SQL GROUP BY and multi-step reporting queries, though it also handles array reshaping and joins.
