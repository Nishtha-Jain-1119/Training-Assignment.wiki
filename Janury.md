# January Highlights: A Recap of Key Topics
## DBMS
* File system v/s DBMS
    * RDBMS
    * Types of keys
* Integrity Constraints
* ER Model and Diagram
    * Entity
    * Attributes
    * Relationships
    * Cardinality of Relationship
* Relational Algebra
* Relational Calculus
* Functional Dependencies
* Normalization
* Transactions and concurrency control
    * ACID
    * Problems due to concurrency
    * Recoverability
    * Serializability
    * Locks
    * Indexing

## SQL
* #### DDL
    * CREATE
    * DROP
    * ALTER
        * ADD
        * DROP
        * RENAME
        * MODIFY
    * TRUNCATE
    * RENAME
* #### DML
    * INSERT
    * UPDATE
    * DELETE
* #### DCL
    * GRANT
    * REVOKE
* #### TCL
    * COMMIT
    * ROLLBACK
    * SAVEPOINT
* #### DQL
    * SELECT
* ##### Filtering and Sorting Data
    * WHERE 
    * DISTINCT
    * TOP
    * LIMIT & OFFSET , FETCH
    * Comparison operator
    * Logical operator
        * AND, OR, NOT 
        * BETWEEN, IS, LIKE, IN
        * ALL, ANY, SOME, EXISTS
    * ORDER BY
* ##### Summarizing Data
    * GROUP BY
    * HAVING
    * Aggregate Function
        * SUM, MAX, MIN, AVG, COUNT
* ##### Combining Tables
    * Inner Join
    * Left Join
    * Right Join
    * Full Outer Join
    * Cross Join
    * Self Join
    * UNION
* ##### Subqueries
    * Correlated Query
## Patterns in Data Model
1. #### Master - Detail entity

SQL query pattern:
```sql
select 
  eh.ENTITY_ID,
  oi.ENTITY_ITEM_SEQ_ID 
from 
  ENTITY_HEADER eh 
  join ENTITY_ITEM ei 
on eh.ENTITY_ID = ei.ENTITY_ID;
```
2. #### Join Entity

![image](https://github.com/Nishtha-Jain-1119/Training-Assignment/assets/127538617/d7e2b728-49ed-4476-b8e6-fa7245735c72)

3. #### Enumerations
* Simply pre-configured set of possible values
4. #### Common entities
* StatusType - StatusItem
* ContactMech
    * PostalAddress
    * TelecomNumber
* Uom
* Geo
