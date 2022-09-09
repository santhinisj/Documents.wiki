# Mongo Db
1. How to create collections?
2. Update and delete documents
3. create users etc.

## what is mongo?
1. no sql Db
1. its called a document Db - data or records are stored as documents and they use json like syntax
 - json is javascript object notation
 - noSql dbs are different from relational dbs like mysql, or postgres wherein you have to map out everything. Here you have to figure out the entire schema like what tables you use, what fields you use, and even the types of fields (string integer etc).
 - here you have to plan out the structure of your db and collection but no predefined structuring before you build the app.
 - Huge advantage - scaling - very easy to scale compared to relational dbs, much faster in most operations.

### Get started with mongo

1. Install community edition of MongoDB
https://www.mongodb.com/docs/manual/installation/
2. Install mongosh[mongo sh - this is the shell you are gonna work with to access and read db queries, once installed open terminal and type mongosh this will open up the shell]
https://www.mongodb.com/docs/mongodb-shell/install/

***


###Using mongosh
- open terminal and type mongosh this will open up the shell
### Commands
- show dbs [ show all dbs]
- use newdb[ open up newdb or create newdb and open it for you]
- show collections[ is like tables in MySQL, where you store the data]
- db.dopdatabase() 
> to drop a database use this inside the use newdb
- cls - clear screen
- exit - to exit out of the shell
- db.users.insertOne({name:"John"})
- db.users.find()
- Every single object that you store inside of a database is called document.
###video
[tutorial](https://www.youtube.com/watch?v=ofme2o29ngU)
