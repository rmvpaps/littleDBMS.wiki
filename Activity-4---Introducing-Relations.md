# Introducing Relations

Relational model
- Relations - Organize related data together - representing entities and relationships among them
- Tuples - related attributes put together
- Operations
    - select
    - project
    - cartesian product
    - joins
    - functions


## Stage 1

We will add concept of relations to our littleDBMS now. In this stage we will not be having an SQL parser, So the user interface will be menu driven program supporting the following operations:
- create relation
- insert tuple into relation
- retrieve all tuples of a given relation

Binary data stored in our database file cannot be distinguished as belonging to one relation - Our storage manager in Activity 3 sees data as records only. Therefore we need another data structure that gives information about relations - metadata or catalog

### Catalog design

Implemented as linklist of relation nodes and persisted in a csv file 
- loaded from text to structure during start of program
- written back to file at end of program

Structure of Relation node
- Relation name
- Start page no
- Last page no
- Last slot no
- no. of records
- page list (only in memory)

### Description of operations

**Create relation**
- Create and initialize a relation node
- Allocate a new page
- Insert it to page list of relation, update start, end pageno
- insert the relation node into catalog structure
- Return success/failure


**insert tuple into relation**
- Search relation in catalog
- ((last slot no++) > PAGESIZE ) => overflow => get new page - add to pagelist - update lastpageno,slot
- storerecord(lastpageno, lastslotno, data)

**retrieve all tuples of a given relation**
- search relation in catalog
- Get pagelist - traverse each page
- if not last page no,
	 readrecordrange(pgno, 0, PAGESIZE, buffer)
- else
	readrecordrange(lastpgno, 0, lastslotno, buffer)
- print contents of buffer