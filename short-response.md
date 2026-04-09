# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**

---

This table violates several normalization rules, starting with First Normal Form (1NF) because the genres column contains multiple values in a single field instead of atomic values. To fix this, genres should be split into a separate table, with one row per genre, and linked back to books through an association table so each value is stored individually.

It also violates Second Normal Form (2NF) because non-key attributes like patron_name, patron_email, book_title, and author_name depend only on part of the data rather than the whole checkout record. For example, patron details depend only on patron_id, and book details depend only on book_id. To fix this, you would create separate tables for patrons and books, so each piece of information depends fully on its own primary key.

Additionally, the table violates Third Normal Form (3NF) due to transitive dependencies, such as author_name depending on the book rather than the checkout itself. This can be resolved by creating an authors table and linking it to books, ensuring that non-key attributes depend only on the primary key of their own table.

A better design would include a patrons table for user information, a books table for book details, an authors table, a genres table, and an association table to connect books and genres. Finally, a checkouts table would link patrons to books using their IDs, eliminating redundancy and keeping the data consistent.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**

---

A one-to-many relationship occurs when one record in a table can be linked to many records in another table, but each of those records belongs to only one parent. A real-world example is a library where one patron can have many checkouts, but each checkout belongs to only one patron. In a relational database, this is represented by placing a foreign key in the “many” table, so the checkouts table would store a reference to the patron it belongs to.

A many-to-many relationship occurs when records in both tables can be related to multiple records in the other table. A common example is books and genres, where a single book can belong to multiple genres, and each genre can include many books. In a relational database, this cannot be represented with just a single foreign key, so an association/bridge table is used to connect the two tables. This association/bridge table stores the foreign keys from both tables, allowing multiple combinations without duplication.

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**

---

Referential integrity is a rule in relational databases that ensures relationships between tables remain valid by requiring that foreign key values always match an existing primary key in another table, or be null if allowed. In PostgreSQL, this is enforced through foreign key constraints, which automatically check inserts, updates, and deletes to prevent broken references. For example, it will block inserting a row with a foreign key that doesn’t exist or deleting a parent row that is still being referenced. Because of this enforcement, you must create the parent table before the child table so the reference can exist. Similarly, when dropping tables, you must remove the child table first before the parent, or PostgreSQL will prevent the action to protect the relationship.

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**

---

An association table needs a unique constraint on the combination of its two foreign key columns to make sure the same relationship is not stored more than once. In PostgreSQL, this prevents duplicate entries that would represent the same connection between two records, which could lead to incorrect counts or misleading data. The specific problem it prevents is having multiple identical relationships, such as linking the same two records repeatedly. Making each column individually unique would not work because it would limit each value to appear only once in the entire table, which breaks valid many-to-many relationships. The goal is to allow repeats in each column separately, but never the same pair together.
