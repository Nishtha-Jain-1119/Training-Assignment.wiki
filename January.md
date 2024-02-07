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
* <b>Filtering and Sorting Data</b>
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
* <b>Summarizing Data</b>
    * GROUP BY
    * HAVING
    * Aggregate Function
        * SUM, MAX, MIN, AVG, COUNT
* <b>Combining Tables</b>
    * Inner Join
    * Left Join
    * Right Join
    * Full Outer Join
    * Cross Join
    * Self Join
    * UNION
* <b>Subqueries</b>
    * Correlated Query

## Patterns in Data Model
#### 1. Master - Detail entity

SQL query pattern:
```sql
select 
  eh.ENTITY_ID,
  ei.ENTITY_ITEM_SEQ_ID 
from 
  ENTITY_HEADER eh 
  join ENTITY_ITEM ei 
on eh.ENTITY_ID = ei.ENTITY_ID;
```
#### 2. Join Entity
* Represent a many-to-many relationship between two entites.
* <b>Example:</b>
    * Party --> Party Role <-- RoleType
    * Product --> Product Feature Appl <-- Product Feature

![image](https://github.com/Nishtha-Jain-1119/Training-Assignment/assets/127538617/d7e2b728-49ed-4476-b8e6-fa7245735c72)

#### 3. Enumerations
* Simply pre-configured set of possible values
#### 4. Common entities
* StatusType - StatusItem

SQL query pattern to find status:
```sql
select 
  eh.ENTITY_ID,
  es.STATUS_ID, 
  es.STATUS_DATEtIME 
from 
  ENTITY_HEADER eh 
  join ENTITY_STATUS es
on eh.ENTITY_ID = es.ENTITY_ID;
```
```sql
select 
  ei.ENTITY_ID, 
  ei.ENTITY_ITEM_SEQ_ID, 
  es.STATUS_ID, 
  es.STATUS_DATEtIME 
from 
  ENTITY_ITEM ei 
  join ENTITY_STATUS es
  on (
    ei.ENTITY_ID = es.ENTITY_ID 
    and ei.ENTITY_ITEM_SEQ_ID = es.ENTITY_ITEM_SEQ_ID
  );

```
* ContactMech
    * PostalAddress
    * TelecomNumber
* Uom
* Geo
#### 5. Entity Type
* is used to describe an entity.
* Recursive --> parentTypeId
* <b>Example</b> 
    * Party --> Party Type
    * Product --> Product Type
    * Order --> Order Type
#### 6. Entity Attribute
* Store instances of name-value pair attribute for given entity.
#### 7. Entity Type Attr
* used to specify which attributes should exist for an entity instance that correspond to the given entityType.
#### 8. History
* FromDate and ThruDate attributes are used to maintain data history.
* When  data becomes outdated, we expire it and generate fresh information.