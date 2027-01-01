# CS403 — Introduction to Modern Database Systems

I completed [Saylor University’s CS403 course](https://learn.saylor.org/course/cs403) online. I passed the **final exam** and earned a **certificate of completion**.

I learned how to design a relational database, organize data across tables, and write **SQL** queries. The course also helped me understand how design decisions affect the accuracy and consistency of stored data.

## What I learned

Each chapter title links to its **PowerPoint slides** in the main folder.

### [Chapter 1 — Introduction to Modern Database Systems](./Chapter-01.pdf)

I learned why storing the same data in separate files can lead to conflicting records. I studied how a **database management system (DBMS)** controls access, coordinates simultaneous updates, and supports backup and recovery. I also compared the hierarchical, network, relational, and NoSQL data models.

### [Chapter 2 — Database Architecture](./Chapter-02.pdf)

I learned how the **three-schema architecture** separates user views, logical design, and physical storage. With **physical data independence**, the storage layout can change without affecting the logical design. I also studied how views present data from a saved query and how indexes speed up searches.

### [Chapter 3 — The Entity-Relationship Model](./Chapter-03.pdf)

I learned to draw **entity-relationship diagrams** to describe entities, their attributes, and the relationships between them. I used **cardinality** to specify how many entities can take part in a relationship. I also distinguished between optional and mandatory participation.

### [Chapter 4 — The Relational Database Model](./Chapter-04.pdf)

I learned to turn an entity-relationship diagram into a set of tables. I chose **primary keys** to identify rows and **foreign keys** to link related records. I also learned how to represent many-to-many relationships with a separate table and enforce **referential integrity**.

### [Chapter 5 — Relational Algebra](./Chapter-05.pdf)

I learned how **selection** filters rows and **projection** chooses columns. I studied when two relations are compatible for union, intersection, and difference. I also worked through how a join can be expressed as a Cartesian product followed by a selection.

### [Chapter 6 — Introduction to Data Normalization](./Chapter-06.pdf)

I used **dependency diagrams** to identify which attributes determine others. I learned how to recognize partial and transitive dependencies and normalize tables through **third normal form (3NF)**. This helped me understand how table design can prevent problems when inserting, updating, or deleting records.

### [Chapter 7 — Introduction to SQL](./Chapter-07.pdf)

I used **Data Definition Language (DDL)** to create and modify tables. With **Data Manipulation Language (DML)**, I added, updated, and deleted records. I used constraints to enforce rules on stored values. I also learned when to use `COMMIT` and `ROLLBACK` to save or undo changes in a transaction.

### [Chapter 8 — Basic SELECT Statements](./Chapter-08.pdf)

I wrote **SELECT queries** to retrieve specific columns and filter rows with `WHERE`. I combined conditions with `AND`, `OR`, and `NOT`. I used `LIKE` to match text patterns and `BETWEEN` to select values within a range. I also learned how to sort results with `ORDER BY` and limit the number of rows returned.

### [Chapter 9 — The JOIN Statement](./Chapter-09.pdf)

I learned how **inner and outer joins** handle rows with no match in another table. I used `GROUP BY` with `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` to summarize the results. I learned the difference between filtering rows with `WHERE` before grouping and filtering groups with `HAVING` afterward.
