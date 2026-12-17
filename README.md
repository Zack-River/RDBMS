# SQL for Data Analysis | شاهد كيف أصبح الفيل والدرفيل أصدقاء

| Section | Topics |
| ------- | ------ |
| [00. Course is not full](#00-course-is-not-full-we-will-need-more-topics-will-be-added-when-got-known) | security · availability · installation · initialization · performance · scalability |
| [01. Installation and Post Installation](#01-installation-and-post-installation) | [Docker](#-docker) · [MySQL setup](#-mysql-setup) · [Databases and tables](#-databases-and-tables) · [Data directory](#-inside-the-default-mysql-dir-varlibmysql) |
| [02. MySQL Design and Modeling](#02-mysql-design-and-modeling) | [Issue no.1](#issue-no1) · [Issue no.2](#issue-no2) · [Issue no.3](#issue-no3) · [Normalization](#db-normalization-levels) · [Example](#example-from-denormalized-to-3nf) · [Keys](#primary-key-vs-foreign-key) · [OLTP vs OLAP](#oltp-vs-olap-databases) |
| [03. Introduction to SQL Language](#03-introduction-to-sql-language) | [DML](#data-manipulation-language-dml) · [DDL](#data-definition-language-ddl) · [DCL](#data-control-language-dcl) · [Collation](#collation) |
| [04. Basic SQL Queries](#04-basic-sql-queries) | [Functions](#functions-and-variables) · [SELECT](#select-from-tables) · [WHERE](#where-clause) · [Prepared](#prepared-statements) · [GROUP BY](#group-by) · [JOINS](#joins) · [Views](#views) |

---

## 00. Course is not full we will need more topics will be added when got known

- topics to be added later: security, availability, installation, initialization, performance, scalability of (mysql, postgresql);

---

## 01. Installation and Post Installation

### 🐳 Docker

#### `docker run --rm -it -v $(pwd)/databases:/usr/databases ubuntu:latest bash`

```mermaid
flowchart LR
    A["💻 local machine<br/>$(pwd)/databases"] <-- "-v (volume)" --> B["📦 ubuntu container<br/>/usr/databases"]
```

- run - pull ubuntu latest image if not existed then create a container using it and start the container;
- --rm - remove the container when it stops;
- -i - interactive mode, keeps the input open so you can type inside the container;
- -t - terminal, gives you a terminal screen inside the container (to see the output nicely);
- -v - connect or map a volume;
- $(pwd) - variable to point to the current dir;
- $(pwd)/databases - directory we want to get mapped from the local machine;
- : - separator between the local path and the container path;
- /usr/databases - map location on the container;
- ubuntu:latest - image name : image version (tag);
- bash - desired process to run as initial process (each container has 1 main process, and it can start as many other processes as you want from inside. when the main one stops the container stops);

> [!IMPORTANT]
> The plain ubuntu image doesn't come with mysql, so install it first: `apt update && apt install -y mysql-server`

### 🔧 MySQL setup

#### `service mysql start`

- start the mysql service;

#### `SHOW PLUGINS;`

- show mysql installed plugins;

#### `ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'P@ssw0rd';`

- ALTER - edit an existing component of the system;
- USER - the user configs like user name and password and etc....;
- 'root'@'localhost' - 'user'@'host' (the host the user is allowed to connect from, ip or just localhost if on same machine);
- IDENTIFIED - how the user proves who he is;
- WITH caching_sha2_password - the authentication plugin used to check the password, if not entered it uses the default (which is caching_sha2_password in mysql 8);
- BY 'P@ssw0rd' - the new password;

### 💾 Databases and tables

#### `SHOW DATABASES;`

- show all the databases created in mysql + sysdbs;

#### `SHOW VARIABLES;`

- show all mysql variables;

#### `SHOW VARIABLES WHERE Variable_name = 'datadir';`

- SHOW VARIABLES - show all the variables;
- WHERE Variable_name - filter on the column called Variable_name;
- 'datadir' - the value we are searching for (the variable we want);
- shows the current mysql data directory on the container;

#### `CREATE DATABASE testdb;`

- create database with the name testdb;

#### `USE testdb;`

- make testdb the current database, so the next queries are executed inside it;

#### `CREATE TABLE tbl1 (id INT, name VARCHAR(20));`

- CREATE TABLE tbl1 - create table with the name tbl1;
- (id INT, name VARCHAR(20)) - create 2 columns inside, id with the type INT and name with the type VARCHAR and max size of 20 chars;

#### `SHOW TABLES FROM testdb;`

- show all tables inside the 'testdb' database;

#### `SELECT * FROM tbl1 LIMIT 10;`

- SELECT * FROM tbl1 - select all the columns in the 'tbl1' table;
- LIMIT 10 - show only 10 rows of the result (not guaranteed to be the "first" ones unless you use ORDER BY);

#### `DESCRIBE table_name;` or `SHOW COLUMNS FROM actor;` or `SHOW CREATE TABLE actor\G`

- DESCRIBE and SHOW COLUMNS - show the columns of this table (field, type, null or not, key, default, extra);
- SHOW CREATE TABLE - show the full CREATE TABLE command that builds this table (with indexes, foreign keys and engine);
- \G - show the result vertically, it ends the query so no need for ; after it;

#### `SOURCE /usr/databases/sakila-db/sakila-schema.sql;`

- SOURCE - execute the sql file;
- sakila-schema.sql creates the structure only (db and tables), then run sakila-data.sql to fill it with data;

### 📁 Inside the default mysql dir "/var/lib/mysql"

```text
/var/lib/mysql
├── testdb/              <- folder for each db
│   └── tbl1.ibd         <- file for each table (data + indexes)
├── mysql/               <- sys db
├── mysql.ibd
├── ibdata1              <- shared by the whole server
└── ...                  <- logs and more
```

- a new folder is created for each db, even the sys dbs (except information_schema, it has no folder);
- inside each db folder a new .ibd file is created for each table (InnoDB);
- indexes are stored inside the same .ibd file of their table, not in separate files;
- there are also shared files for the whole server like ibdata1 and the logs (caches live in the memory not in files);

---

## 02. MySQL Design and Modeling

- `for a relational database to be a RDB it must be drawn(represented) and storing data in tables format or shape` "any thing else is NRDB;
- tables represent entities, as each 1 is a whole object or story of the big book (db);
- each table is a row(horz) * column(vert);
- the table itself is called a relation, and the rows are called records (or tuples) as all the values in the row are related to 1 person or id or whatever;
- columns can be called fields or attributes (each column describes 1 detail about the person - 1 attribute);
- main goal of the RDB is to tell a story using data representation as records;

```text
                 column / field / attribute
                              ↓
             ┌───────────┬────────────┬─────────┐
             │ StudentID │ GivenNames │ Surname │
             ├───────────┼────────────┼─────────┤
             │ 12345121  │ Sarah      │ Doe     │
row/record → │ 12345303  │ Susan      │ Smith   │
             └───────────┴────────────┴─────────┘
              the whole table = relation (entity: student)
```

### Issue no.1

> 🔑 = primary key · 🔗 = foreign key · **bold rows** = the rows we are talking about

`susan smith is a student who got 75% in Computing Mathematics (that's a story) and you know also susan smith got 80% in Computing Mathematics (wtf?) now we have an issue of the redundancy but that will happen till we know that they are 2 different persons but sharing the same name, so how to solve that?`

| GivenNames     | Surname   | CourseName                | Pctg   |
| -------------- | --------- | ------------------------- | ------ |
| John Paul      | Bloggs    | Data Science              | 72     |
| Sarah          | Doe       | Programming 1             | 87     |
| John Paul      | Bloggs    | Computing Mathematics     | 43     |
| John Paul      | Bloggs    | Computing Mathematics     | 65     |
| Sarah          | Doe       | Data Science              | 65     |
| **Susan (hi)** | **Smith** | **Computing Mathematics** | **75** |
| Susan          | Smith     | Programming 1             | 55     |
| **Susan (hi)** | **Smith** | **Computing Mathematics** | **80** |

- "The Primary Key" - a unique id for each student, now we can say susan smith with the SID "12345876" got 75% while the one with the SID "12345303" got 80% (ok that's now makes sense :)
- the primary key must never repeat in its table. SID repeats in the table below, so it identifies the student but it's not enough to be the primary key of this marks table (more in Issue no.2);

| 🔑 StudentID  | GivenNames | Surname   | CourseName                | Year     | Pctg   |
| ------------ | ---------- | --------- | ------------------------- | -------- | ------ |
| 12345678     | John Paul  | Bloggs    | Data Science              | 2019     | 72     |
| 12345121     | Sarah      | Doe       | Programming 1             | 2020     | 87     |
| 12345678     | John Paul  | Bloggs    | Computing Mathematics     | 2019     | 43     |
| 12345678     | John Paul  | Bloggs    | Computing Mathematics     | 2020     | 65     |
| 12345121     | Sarah      | Doe       | Data Science              | 2020     | 65     |
| **12345876** | **Susan**  | **Smith** | **Computing Mathematics** | **2019** | **75** |
| 12345876     | Susan      | Smith     | Programming 1             | 2019     | 55     |
| **12345303** | **Susan**  | **Smith** | **Computing Mathematics** | **2020** | **80** |

### Issue no.2

`now the boy called john paul with the SID "12345678" got 43% in Computing Math (poor guy 🥲), also john with the SID "12345678" got 65% in Computing Math (🤨).`

| StudentID    | GivenNames         | Surname    | CourseName                | Year     | Pctg   |
| ------------ | ------------------ | ---------- | ------------------------- | -------- | ------ |
| 12345678     | John Paul          | Bloggs     | Data Science              | 2019     | 72     |
| 12345121     | Sarah              | Doe        | Programming 1             | 2020     | 87     |
| **12345678** | **John Paul (hi)** | **Bloggs** | **Computing Mathematics** | **2019** | **43** |
| **12345678** | **John Paul (hi)** | **Bloggs** | **Computing Mathematics** | **2020** | **65** |
| 12345121     | Sarah              | Doe        | Data Science              | 2020     | 65     |
| 12345876     | Susan              | Smith      | Computing Mathematics     | 2019     | 75     |
| 12345876     | Susan              | Smith      | Programming 1             | 2019     | 55     |
| 12345303     | Susan              | Smith      | Computing Mathematics     | 2020     | 80     |

- yeah now we have a real issue how 1 person can get 2 marks in the same subject => he had to take the exam again after he failed (😅). the Year helps here, but he can retake it in the same year, so we forgot to add the semester column;
- now the primary key is made of more than 1 column (composite key): StudentID + CourseName + Year + Sem;

| 🔑 StudentID  | GivenNames         | Surname    | 🔑 CourseName              | 🔑 Year   | 🔑 Sem | Pctg   |
| ------------ | ------------------ | ---------- | ------------------------- | -------- | ----- | ------ |
| 12345678     | John Paul          | Bloggs     | Data Science              | 2019     | 2     | 72     |
| 12345121     | Sarah              | Doe        | Programming 1             | 2020     | 1     | 87     |
| **12345678** | **John Paul (hi)** | **Bloggs** | **Computing Mathematics** | **2019** | **2** | **43** |
| **12345678** | **John Paul (hi)** | **Bloggs** | **Computing Mathematics** | **2020** | **1** | **65** |
| 12345121     | Sarah              | Doe        | Data Science              | 2020     | 1     | 65     |
| 12345876     | Susan              | Smith      | Computing Mathematics     | 2019     | 1     | 75     |
| 12345876     | Susan              | Smith      | Programming 1             | 2019     | 2     | 55     |
| 12345303     | Susan              | Smith      | Computing Mathematics     | 2020     | 1     | 80     |

### Issue no.3

`We have to reduce the disk storage usage it's very expensive;`

- let's normalize the db so we don't type the same data twice by making new table that has the name and id for each student and let's always refer to him with his id.
- it's not only storage: if a name is written many times and you edit only 1 of them, the db will tell 2 different stories.

#### Student_Details

| 🔑 StudentID | GivenNames | Surname |
| ----------- | ---------- | ------- |
| 12345121    | Sarah      | Doe     |
| 12345303    | Susan      | Smith   |
| 12345678    | John Paul  | Bloggs  |
| 12345876    | Susan      | Smith   |

#### Student_Marks

| 🔑🔗 StudentID | 🔑 CourseName          | 🔑 Year | 🔑 Sem | Pctg |
| ------------ | --------------------- | ------ | ----- | ---- |
| 12345678     | Data Science          | 2019   | 2     | 72   |
| 12345121     | Programming 1         | 2020   | 1     | 87   |
| 12345678     | Computing Mathematics | 2019   | 2     | 43   |
| 12345678     | Computing Mathematics | 2020   | 1     | 65   |
| 12345121     | Data Science          | 2020   | 1     | 65   |
| 12345876     | Computing Mathematics | 2019   | 1     | 75   |
| 12345876     | Programming 1         | 2019   | 2     | 55   |
| 12345303     | Computing Mathematics | 2020   | 1     | 80   |

- StudentID is the primary key in Student_Details, and a "Foreign Key" in Student_Marks (it points to the other table);

```mermaid
erDiagram
    Student_Details ||--o{ Student_Marks : "has"
    Student_Details {
        int StudentID PK
        string GivenNames
        string Surname
    }
    Student_Marks {
        int StudentID PK, FK
        string CourseName PK
        int Year PK
        int Sem PK
        int Pctg
    }
```

### DB Normalization Levels

- each level builds on the one before it, so to be in 3NF you must be in 2NF, and to be in 2NF you must be in 1NF;

```mermaid
flowchart LR
    D["Denormalized"] -- "1 value per cell" --> A["1NF"]
    A -- "depend on the whole key" --> B["2NF"]
    B -- "depend on nothing but the key" --> C["3NF"]
```

#### The First Normal Form (1NF)

- eliminate repeating groups in individual tables:
  `don't make columns like Class1, Class2, Class3 and don't put 2 values in 1 cell like "101-07, 143-01", each cell holds only 1 value`
- create separate table for each set of related data:
  `why to add all the information about the dr of the subject in the user grades while you can separate them into new table called course details and we just use the course id to refer to it instead of using all this into the student table as we don't want to know the story like: ahmed with the id 14 in 2019 sem 1 got 73% in the math subject which is taught by Dr.Ali`
- identify each set of related data with a primary key:
  `use the national id to know all the data about ahmed and his family instead of rewriting them on each paper 🤷🏻`

#### The Second Normal Form (2NF)

- create separate tables for sets of values that apply to multiple records.
- relate these tables with a foreign key.
  `so the student with the id 2 got 80 in math who is this? who is this? i remember that i wrote it some where. hmmmm i will write which table this id points to from now on`
- every column must depend on the whole primary key not only a part of it:
  `the name depends on StudentID only, it doesn't care about the course or the year or the sem, so it goes to Student_Details (that's what we did in Issue no.3)`

#### The Third Normal Form (3NF)

- eliminate fields that don't depend on the key:
  `if a column depends on another normal column (not the key) move them together to a new table, like the advisor room which depends on the advisor not on the student`

### Example: from Denormalized to 3NF

> ⚠️ = the problem that the next step fixes

#### Denormalized

| Student# | Advisor | Adv-Room | ⚠️ Class1 | ⚠️ Class2 | ⚠️ Class3 |
| -------- | ------- | -------- | -------- | -------- | -------- |
| 1022     | Jones   | 412      | 101-07   | 143-01   | 159-02   |
| 4123     | Smith   | 216      | 201-01   | 211-02   | 214-01   |

`what if the student is in class 1 and this is his first year now what to type in class 2 and 3? and what if he takes a 4th class?`

- simply blank (nulls and this is a nightmare and need extra effort => better to remove it) and that's bad presenting and modeling so we will make it only 1 class column with all the class ids inside it, and no problem to repeat his number.

#### 1NF

| 🔑 Student# | ⚠️ Advisor | ⚠️ Adv-Room | 🔑 Class# |
| ---------- | --------- | ---------- | -------- |
| 1022       | Jones     | 412        | 101-07   |
| 1022       | Jones     | 412        | 143-01   |
| 1022       | Jones     | 412        | 159-02   |
| 4123       | Smith     | 216        | 201-01   |
| 4123       | Smith     | 216        | 211-02   |
| 4123       | Smith     | 216        | 214-01   |

- now there is no space we claimed but at least no nulls.
- primary key here is Student# + Class#.
- what is this why we are repeating the adv and his room for each time we repeat the student? they depend on Student# only not on Class#, just let's separate the student in a table with these and let's only repeat his id when needed in the other tables (now we claimed the storage back).

#### 2NF

- Students

| 🔑 Student# | Advisor | ⚠️ Adv-Room |
| ---------- | ------- | ---------- |
| 1022       | Jones   | 412        |
| 4123       | Smith   | 216        |

- Registration

| 🔑🔗 Student# | 🔑 Class# |
| ----------- | -------- |
| 1022        | 101-07   |
| 1022        | 143-01   |
| 1022        | 159-02   |
| 4123        | 201-01   |
| 4123        | 211-02   |
| 4123        | 214-01   |

- still 1 problem: the advisor room depends on the advisor not on the student, so we can remove it from here as we can easily know the room by knowing the advisor, it's constant information and can be deducted.

#### 3NF

- Students

| 🔑 Student# | 🔗 Advisor |
| ---------- | --------- |
| 1022       | Jones     |
| 4123       | Smith     |

- Faculty (all the info about the advisor lives here, like his room and department)

| 🔑 Name | Room | Dept |
| ------ | ---- | ---- |
| Jones  | 412  | 42   |
| Smith  | 216  | 42   |

- Registration

| 🔑🔗 Student# | 🔑 Class# |
| ----------- | -------- |
| 1022        | 101-07   |
| 1022        | 143-01   |
| 1022        | 159-02   |
| 4123        | 201-01   |
| 4123        | 211-02   |
| 4123        | 214-01   |

```mermaid
erDiagram
    Faculty ||--o{ Students : "advises"
    Students ||--o{ Registration : "takes"
    Faculty {
        string Name PK
        int Room
        int Dept
    }
    Students {
        int Student_No PK
        string Advisor FK
    }
    Registration {
        int Student_No PK, FK
        string Class_No PK
    }
```

- so we start with the superset that has all the information and let's put them in 1 table.
- after that we separate them into subsets, and whatever can be deducted from other simpler information or columns gets its own subset, with more subsets in each normalization form or level.

### Primary Key vs Foreign Key

- ***Key:*** `a column or a combination of columns (at least 1 and at most all of them) whose value identifies 1 row only, so whenever we call the Key it will always output only 1 deterministic row telling only 1 unique story.`
- ***Candidate Keys:*** `all the keys with the least amount of columns (if you remove any column from them they stop identifying the row), like StudentID and NationalID in the students table.`
- ***Primary Key:*** `the 1 candidate key we choose to be the official id of the row (can't repeat and can't be NULL, main goal is to link between 2 tables and for search). the other candidates are called alternate keys.`
- ***Foreign Key:*** `Primary Key but used outside his table (used in table 'B') to represent his original table (table 'A') whole row data into this foreign table (table 'B') without the need to rewrite the whole row again (representing the same story again with only 1 value and its values must exist in the primary key of the original table or be NULL);`

```sql
CREATE TABLE Student_Details (
    StudentID  INT PRIMARY KEY,
    NationalID CHAR(14) UNIQUE,      -- candidate (alternate) key
    GivenNames VARCHAR(50),
    Surname    VARCHAR(50)
);

CREATE TABLE Student_Marks (
    StudentID  INT,
    CourseName VARCHAR(50),
    Year       INT,
    Sem        TINYINT,
    Pctg       DECIMAL(5,2),
    PRIMARY KEY (StudentID, CourseName, Year, Sem),                -- composite key
    FOREIGN KEY (StudentID) REFERENCES Student_Details (StudentID) -- points to table 'A'
);
```

### OLTP vs OLAP Databases

- ***OLTP (Online Transaction Processing - RDBMS):*** `everything or action / transaction got written in the db (better for CRUD operations, saves disk space, preferred to be normalized, optimized for heavy writing) => CREATE, READ, UPDATE, DELETE;`
- ***OLAP (Online Analytical Processing - DATA Warehouse):*** `reporting of some analytics about millions of saved data in the db to deduct or form a conclusion or report (better to be denormalized as it consumes heavy resources in the read, optimized for write once, read many times) => READ, ANALYZE`
- each is a separate db derived from the original db to do only 1 task to reserve the performance, security and availability (a huge READ competes with the writes for resources and can lock the targeted tables from modification or change) or can be the same db if this is the only objective of creation (rarely);

```mermaid
flowchart LR
    A["🧾 OLTP<br/>(MySQL, PostgreSQL)"] -- "copy data (ETL)" --> B["📊 OLAP<br/>(Data Warehouse)"]
    B --> C["📈 reports and analytics"]
```

| | OLTP | OLAP |
| --- | ---- | ---- |
| Purpose | run the business, every transaction | analyze the business, reports |
| Operations | CREATE, READ, UPDATE, DELETE | READ, ANALYZE |
| Design | normalized | denormalized |
| Optimized for | heavy writing | write once, read many times |

---

## 03. Introduction to SQL Language

### Data Manipulation Language (DML)

`any query that manipulate the data in the db (rows and columns)`

***SELECT*** , ***INSERT*** , ***UPDATE*** , ***DELETE*** , ***MERGE*** *(compare source and target then INSERT / UPDATE / DELETE, not supported in MySQL)* , ***UPSERT*** *(INSERT, and UPDATE instead if it already exists, in MySQL: INSERT ... ON DUPLICATE KEY UPDATE)*

- SELECT is sometimes separated into its own group called DQL (Data Query Language);

### Data Definition Language (DDL)

`any query that manipulates the db structure (db and tables)`

***CREATE*** , ***ALTER*** , ***DROP*** , ***TRUNCATE***

### Data Control Language (DCL)

`user related configs, security, permissions`

***GRANT*** , ***REVOKE***

### Collation

- collate or collation is the set of rules (behaviour) the engine follows to compare and sort the chars of a character set;
- accent sensitive means whether the engine can differ between same letters but with different marks or not, for example the "a" in english and "à" are different if it's sensitive and the same if not;
- we can use the collate in these positions (server, db, table, column and query), and the most specific one overrides the one before it:
  1. in db creation
  2. in table or column creation
  3. in query writing
- format of collation is: charset_UCAversion_accent_case;

| Part | Meaning |
| ---- | ------- |
| utf8mb4 | character set supporting full Unicode, including emojis and supplementary characters |
| 0900 | based on Unicode Collation Algorithm (UCA) version 9.0.0 |
| as / ai | accent sensitive (a ≠ à) / accent insensitive (a = à) |
| cs / ci | case sensitive (a ≠ A) / case insensitive (a = A) |

> `utf8mb4_0900_as_cs` = utf8mb4 + UCA 9.0.0 + accent sensitive + case sensitive (the mysql 8 default is `utf8mb4_0900_ai_ci`)

```sql
SET NAMES utf8mb4;                                                    -- the connection must be utf8mb4 first, or the next lines fail on latin1
CREATE DATABASE testdb COLLATE utf8mb4_0900_as_cs;                    -- 1. in db creation
CREATE TABLE tbl2 (name VARCHAR(20) COLLATE utf8mb4_0900_ai_ci);      -- 2. in table / column creation
SELECT 'a' = 'à' COLLATE utf8mb4_0900_ai_ci;                          -- 3. in query writing => 1 (same)
SELECT 'a' = 'à' COLLATE utf8mb4_0900_as_cs;                          -- 3. in query writing => 0 (different)
SHOW COLLATION LIKE 'utf8mb4_0900%';                                  -- show all of them
```

## 04. Basic SQL Queries

> all the examples use the `sakila` database (run `USE sakila;` or write `sakila.` before the table name);

### Functions and Variables

#### Date functions

#### `SELECT ADDDATE('2022-12-08', 24) AS dating;`

- SELECT - print the result of what comes next;
- ADDDATE('2022-12-08', 24) - add 24 days to a specific date (the date format is year-month-day);
- AS dating - give the output column the name (alias) dating;
- result => 2023-01-01;

```sql
SELECT
    ADDDATE(CURDATE(), 24),
    DAY(CURDATE()),
    DAYNAME(CURDATE()),
    MONTH(CURDATE()),
    MONTHNAME(CURDATE());
```

- CURDATE() - today's date (so the result is different every day);
- ADDDATE(CURDATE(), 24) - today + 24 days;
- DAY() - the day number in the month, DAYNAME() - the day name like Monday;
- MONTH() - the month number, MONTHNAME() - the month name like December;

#### String functions

#### `SELECT CONCAT_WS(' ', 'my', 'name', 'is', 'Z');`

- CONCAT_WS - concat with separator (WS = with separator);
- ' ' - the separator, the first value is always the separator;
- 'my', 'name', 'is', 'Z' - the values to be joined;
- result => my name is Z;

#### `SELECT LENGTH(CONCAT_WS(' ', 'my', 'name', 'is', 'Z'));`

- inner then outer => the function inside runs first then the outer one uses its result;
- LENGTH - number of bytes of the text (chars for english letters);
- result => 12;

#### `SELECT LOWER('AhMeD');`

- convert all the letters to small letters => ahmed;
- UPPER('AhMeD') is the opposite => AHMED;

#### `SELECT LEFT('123456789', 3);`

- the first 3 chars from the left => 123;

#### `SELECT RIGHT('123456789', 3);`

- the last 3 chars from the right => 789;

#### `SELECT SUBSTR('123456789', 3, 8);`

- SUBSTR(text, start, length) - start from char no.3 and take up to 8 chars (the third value is the length not the end char no.);
- result => 3456789 (only 7 chars were left);

#### `SELECT TRIM('   X   Y    ');`

- remove the spaces at the start and end only, the spaces in the middle stay;
- result => X   Y;

#### `SELECT TRIM(LEADING 'x' FROM 'xbarx');`

- LEADING - remove the x from the start only => barx;

#### `SELECT TRIM(TRAILING 'x' FROM 'xbarx');`

- TRAILING - remove the x from the end only => xbar;

#### `SELECT TRIM(BOTH 'x' FROM 'xbarx');`

- BOTH - from both the start and the end => bar;

#### Logic functions

#### `SELECT TRUE, FALSE;`

- there is no real boolean type in mysql, TRUE is 1 and FALSE is 0;

#### `SELECT 'b' IN ('a', 'b', 'c');`

- check if 'b' is one of the values in the list => 1 (true);

#### `SELECT 'b' NOT IN ('a', 'b', 'c');`

- check if 'b' is not in the list => 0 (false);

#### `SELECT INSTR('abcdefg', 'f') IS TRUE;`

- INSTR - the position of 'f' inside the text, the first char is position 1 => 6;
- IS TRUE - any number but 0 is true => 1, so the text contains 'f';

#### `SELECT INSTR('abcdefg', 'x') IS TRUE;`

- 'x' is not found so INSTR gives 0 => IS TRUE gives 0, so the text doesn't contain 'x';

#### `SELECT ISNULL(NULL);`

- is NULL a NULL? :) => 1;

#### `SELECT ISNULL(1/0);`

- is 1/0 a NULL? :) => 1, dividing by 0 in a select gives NULL (and a warning) not an error;

#### `SELECT ISNULL('');`

- it's an empty string not a NULL => 0, NULL means no value at all;

#### `SELECT 5 BETWEEN 1 AND 10;`

- is 5 between 1 and 10? => 1, the 2 ends are included;

#### `SELECT IF(5 > 4, 'TRUE', 'FALSE');`

- IF(condition, value_if_true, value_if_false) - check if 5 > 4 is true return 'TRUE' else return 'FALSE';
- result => TRUE;

#### User variables

#### `SET @var5 := 5;`

- SET - assign a value to a variable;
- @var5 - user variable, starts with @ and lives only in the current session (connection);
- := - assign operator;

#### `SET @vara = 'a';`

- set the value of vara to a (after SET both `=` and `:=` assign);

#### `SELECT @var5, @vara, @var10 := 10;`

- result => 5, a, 10;
- @var5 and @vara were set above in the same session, if they weren't set they will print NULL;
- @var10 := 10 - assign while selecting, so @var10 has the value 10 from now on (assigning inside select is deprecated in mysql 8, better to use SET);

#### `SELECT @var11 = 11;`

- `=` outside SET is a comparison operator not assign;
- @var11 was never set so it's NULL and NULL = 11 gives NULL;

### SELECT from tables

#### `SELECT actor_id FROM sakila.actor LIMIT 10;`

- SELECT actor_id - the column we want;
- FROM sakila.actor - database.table;
- LIMIT 10 - only the first 10 rows;

#### `SELECT COUNT(actor_id) FROM sakila.actor;`

- COUNT - count the rows that have a value in actor_id (it doesn't count NULLs);

#### `SELECT * FROM sakila.actor LIMIT 10;`

- `*` - all the columns;

#### `SELECT actor_id, first_name FROM sakila.actor LIMIT 10;`

- more than 1 column separated by a comma, and they print in the order we wrote;

#### `SELECT DISTINCT first_name FROM sakila.actor;`

- DISTINCT - remove the duplicated values, each first name prints once;

```sql
SELECT DISTINCT
    CONCAT_WS('*', LEFT(first_name, 1), RIGHT(first_name, 1)) AS initials
FROM sakila.actor
ORDER BY initials
LIMIT 20;
```

- CONCAT_WS('*', LEFT(first_name, 1), RIGHT(first_name, 1)) - join the first and last letter of the name with a star (example: PENELOPE => P*E);
- AS initials - the name of the new column;
- DISTINCT - remove the duplicated results;
- ORDER BY initials - sort the result by the new column (you can use the alias here);
- LIMIT 20 - only 20 rows;

#### `SELECT *, '🤷' AS emoji FROM sakila.actor LIMIT 5, 10;`

- '🤷' AS emoji - add a new column with the same constant value in all the rows;
- LIMIT 5, 10 - skip the first 5 rows and pick 10 (LIMIT offset, count) same as `LIMIT 10 OFFSET 5`;

#### `SELECT *, CURDATE() AS fetch_date FROM sakila.actor LIMIT 5, 10;`

- same but the new column is calculated (the date we fetched the data on);

#### `TABLE sakila.actor;`

- same as `SELECT * FROM sakila.actor;` (mysql 8.0.19+);
- if there is no primary key to work as indexer the rows will be ordered by the input order of these data (innodb uses a hidden row id), and with a primary key they come ordered by it;
- but this order is **never guaranteed**, if you need an order write ORDER BY;

#### ORDER BY

```sql
SELECT *
FROM sakila.actor
ORDER BY first_name, last_name;
```

- ORDER BY first_name, last_name - sort by first name then if 2 names are the same sort them by last name;
- ASC (smallest first) is the default, write DESC to reverse it;

#### LIMIT

```sql
SELECT actor_id, first_name
FROM sakila.actor
LIMIT 5, 10;       -- skip 5 and pick 10 => rows 6 to 15

SELECT actor_id, first_name
FROM sakila.actor
LIMIT 50, 10;      -- skip 50 and pick 10 => rows 51 to 60
```

#### UNION

- combine the result of 2 statements that have the same number of columns (and compatible types);

```sql
(SELECT actor_id, first_name FROM sakila.actor LIMIT 5, 10)
UNION
(SELECT actor_id, first_name FROM sakila.actor LIMIT 50, 10);
```

- the () are needed to use LIMIT inside each statement;
- UNION removes the duplicated rows, UNION ALL keeps them and it's faster;
- the column names come from the first statement;

### WHERE clause

- filter the rows before anything else, only the rows that make the condition true stay;

#### `SELECT * FROM sakila.film_text;`

- all the films (the table we will filter);

#### `SELECT * FROM sakila.film_text WHERE film_id < 10;`

- any film its id less than 10;

#### `SELECT * FROM sakila.film_text WHERE film_id BETWEEN 16 AND 90;`

- film its id between 16 and 90 (both included);

#### `SELECT * FROM sakila.film_text WHERE LENGTH(title) < 10;`

- any film its title length less than 10 (you can use a function inside WHERE);

#### `SELECT * FROM sakila.film_text WHERE title LIKE 'Ar%';`

- LIKE - search for a pattern;
- % - any number of chars (even none), _ - exactly 1 char;
- any film starts with Ar;

#### `SELECT * FROM sakila.film_text WHERE title LIKE 'Ar%' AND film_id < 38;`

- any film starts with Ar and its film id less than 38;
- AND - both conditions must be true, OR - 1 of them is enough, NOT - reverse it;

#### `SELECT * FROM sakila.film_text WHERE LOCATE('drama', description) > 0;`

- LOCATE - position of the word inside the text and 0 if not found, so `> 0` means it exists;
- any film that has the word drama in the description;

### Prepared Statements

- save a query under a name for statement reuse;

```sql
PREPARE sql_stmt FROM 'SELECT * FROM sakila.film_text WHERE title LIKE "Ar%" AND film_id < ?';
SET @id = 38;
EXECUTE sql_stmt USING @id;
```

- PREPARE sql_stmt FROM '...' - before we execute the engine parses the query once, and the ? is a place for a value that will come later (it also protects from sql injection);
- SET @id = 38 - set value 38 to variable id;
- EXECUTE sql_stmt USING @id - execute the statement using the var id as a value for the ? in the saved/prepared statement;

```sql
PREPARE sql_stmt FROM 'SELECT * FROM sakila.film_text WHERE title LIKE ? AND film_id < ?';
SET @text := 'Ar%';
SET @id = 38;
EXECUTE sql_stmt USING @text, @id;
DEALLOCATE PREPARE sql_stmt;
```

- more than 1 ? => the values are used by order (first ? gets @text then the second gets @id);
- preparing with the same name replaces the old statement;
- DEALLOCATE PREPARE - delete the prepared statement when finished (it dies anyway when the session closes);

### GROUP BY

- ***aggregate function:*** `a function that returns only 1 value about the given data (each group of rows) like AVG, COUNT, SUM, MIN, MAX`

#### `SELECT * FROM sakila.rental;`

- print all columns in the rental table;

#### `SELECT customer_id, rental_id FROM sakila.rental;`

- print customer and rental id for each row in the rental table (the same customer repeats a lot);

```sql
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id;
```

- select the customer id and the count of all his rentals using the rental id;
- GROUP BY customer_id - make 1 group for each customer id, then the aggregate function runs on each group so we get 1 row per customer;
- any column in SELECT that isn't inside an aggregate function must be in the GROUP BY;

```sql
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id
ORDER BY customer_id DESC;
```

- same but order them descending by the customer id (ASC is the default so DESC must be written);

```sql
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id
ORDER BY COUNT(rental_id) DESC;
```

- print the customer id and count of rent times for each customer id then order that descending based on the rental count (you can order by an aggregate function);

```sql
SELECT customer_id, SUM(amount)
FROM sakila.payment
GROUP BY customer_id
ORDER BY SUM(amount) DESC;
```

- print the customer id and the total of payments he paid (grouped by this id);
- then order them by the highest total pay for each customer descending;

#### HAVING

```sql
SELECT customer_id, SUM(amount)
FROM sakila.payment
GROUP BY customer_id
HAVING SUM(amount) > 150
ORDER BY SUM(amount) DESC;
```

- print the customer id and the total of payment he paid, only the ones with total amount more than 150 => HAVING not WHERE;
- HAVING works as a filter on the groups, so it filters them only after the grouping and calculation;
- WHERE won't work here as it works on the raw data before the grouping process, so it can't know the SUM yet (and that's not logical);
- then order them by the highest total pay for each customer descending;
- order of writing: SELECT => FROM => WHERE => GROUP BY => HAVING => ORDER BY => LIMIT;

### JOINS

`combine data linked by a key but lives in 2 or more different tables`

#### `SELECT category_id FROM sakila.category;`

- return the category ids (the table 'A', each id appears once);

#### `SELECT film_id, category_id FROM sakila.film_category;`

- films and category ids (the table 'B', category_id here is a foreign key to the category table);

| Join | Returns | NULLs |
| ---- | ------- | ----- |
| INNER JOIN | only the rows that match in both tables | no unmatched rows |
| LEFT JOIN | all the left table + the matches from the right | right columns when no match |
| RIGHT JOIN | all the right table + the matches from the left | left columns when no match |
| FULL OUTER JOIN | all the rows of both tables | both sides when no match |
| CROSS JOIN | every row of the left with every row of the right | none |

#### 01. Inner Join (default)

- records that match fully between the 2 tables, a row without a match in the other table is dropped;
- the join key itself can't be NULL here, as NULL never equals anything;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
INNER JOIN sakila.film_category fc
ON c.category_id = fc.category_id;
```

- category c / film_category fc - give each table a short name (alias);
- INNER JOIN ... ON - join the 2 tables when the condition is true;
- fc.film_id - table alias . column name, to know which table the column comes from;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
JOIN sakila.film_category fc
USING (category_id);
```

- JOIN alone is the same as INNER JOIN as it's the default so it can be used without INNER;
- USING (category_id) - same as ON while both columns got the same name;

```sql
SELECT f.title AS Title, c.name AS Genre
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
JOIN sakila.film AS f ON fc.film_id = f.film_id
ORDER BY LEFT(f.title, 1), c.category_id ASC;
```

- more than 2 tables => just write another JOIN, the result of the first join is joined to the next table;
- ORDER BY LEFT(f.title, 1), c.category_id - order by the first letter of the title then by the category id;

```sql
SELECT c.name AS Genre, COUNT(fc.film_id) AS `Count`
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
GROUP BY Genre
ORDER BY COUNT(fc.film_id) DESC;
```

- join then group => the number of films in each genre, ordered by the biggest;
- GROUP BY Genre - mysql allows using the alias here;

#### 02. Left Join

- order matters as what got written first is the left;
- print all the data in the left table;
- and data that matches its id from the right table;
- if any row on the left hasn't a match on the right, its right columns stay NULL;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
LEFT JOIN sakila.film_category fc
USING (category_id);
```

```sql
-- OR (same result)
SELECT fc.film_id, c.category_id, c.name
FROM sakila.film_category fc
RIGHT JOIN sakila.category c
USING (category_id);
```

- A LEFT JOIN B is the same as B RIGHT JOIN A;

```sql
SELECT f.film_id, f.title
FROM sakila.film f
LEFT JOIN sakila.inventory i USING (film_id)
WHERE i.inventory_id IS NULL;
```

- the NULLs show up when there is no match, here the films that are not in any inventory;
- WHERE ... IS NULL after a left join gives the rows that exist only in the left table;

#### 03. Right Join

- order matters as what got written last is the right;
- print all the data in the right table;
- and data that matches its id from the left table;
- if any row on the right hasn't a match on the left, its left columns stay NULL;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
RIGHT JOIN sakila.film_category fc
USING (category_id);
```

```sql
-- OR (same result)
SELECT fc.film_id, c.category_id, c.name
FROM sakila.film_category fc
LEFT JOIN sakila.category c
USING (category_id);
```

#### 04. Full Outer Join

- union of both tables;
- NOTE: we start with the left table to print it fully;
- then print the right table fully;
- can have NULL values (sum of left and right NULL values);
- mysql doesn't support FULL OUTER JOIN, so we do a LEFT JOIN then UNION then a RIGHT JOIN;

```sql
SELECT category_id, c.name, fc.film_id
FROM sakila.category c
LEFT JOIN sakila.film_category fc USING (category_id)
UNION
SELECT category_id, c.name, fc.film_id
FROM sakila.category c
RIGHT JOIN sakila.film_category fc USING (category_id);
```

- UNION removes the matched rows that came out twice (once from each join), UNION ALL would keep them;
- with USING write the column name without the table name (`category_id` not `c.category_id`) or the right-only rows will show NULL in it;

#### 05. Cross Join

- product of each row in the left table with all the rows on the right table;
- no ON or USING because there is no condition;
- the result rows = left rows * right rows;

```sql
SELECT c.name AS category, l.name AS language
FROM sakila.category c
CROSS JOIN sakila.language l;
```

- 16 categories * 6 languages = 96 rows;

#### 06. Self Join

- joining a table with itself, it's not a new join type, it's a normal join (inner, left, ...) but both sides are the same table;
- used when a row points to another row in the same table, like an employee and his manager (the manager is an employee too);
- we must give the table 2 different aliases so the engine deals with it as 2 copies;

`who are the employees that earn more than their managers?`

Employee

| 🔑 id | name  | salary | 🔗 managerId |
| ---- | ----- | ------ | ----------- |
| 1    | Joe   | 70000  | 3           |
| 2    | Henry | 80000  | 4           |
| 3    | Sam   | 60000  | NULL        |
| 4    | Max   | 90000  | NULL        |

```sql
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m
ON e.managerId = m.id
WHERE e.salary > m.salary;
```

- Employee e - the first copy, we look at it as the employees;
- Employee m - the second copy, we look at it as the managers;
- ON e.managerId = m.id - put beside each employee the row of his manager (managerId is a foreign key pointing to id in the same table);
- WHERE e.salary > m.salary - keep only the ones who earn more than their manager;
- SELECT e.name AS Employee - print the name from the employee copy (m.name would be the manager name);

how it works:

1. FROM + JOIN + ON => match each employee with his manager:

| e.name | e.salary | e.managerId | m.id | m.name | m.salary |
| ------ | -------- | ----------- | ---- | ------ | -------- |
| Joe    | 70000    | 3           | 3    | Sam    | 60000    |
| Henry  | 80000    | 4           | 4    | Max    | 90000    |

- Sam and Max have no manager (NULL) and NULL never equals anything, so the inner join drops them;

2. WHERE => Joe: 70000 > 60000 ✅ stays, Henry: 80000 > 90000 ❌ removed;
3. SELECT => the result:

| Employee |
| -------- |
| Joe      |

> to see all the employees with their managers, even the ones without a manager, use a LEFT JOIN: `SELECT e.name, m.name AS Manager FROM Employee e LEFT JOIN Employee m ON e.managerId = m.id;`

### Views

- for reusability of a saved query => Data Definition Language (DDL);
- write the long query once and call it by name, and the view is always up to date as it reads the tables each time;
- a normal view doesn't save the data or a faster plan, it runs the query behind it every time, so it gives no performance gain;
- abstract the table structure by giving access to the view instead of the actual table:
  1. you are hiding the actual schema from the developer (security);
  2. flexibility to modify or update the table structure without causing any failure on the developer side by this change, same names and structure of the view but pointing to the new form;

```sql
CREATE OR REPLACE VIEW vw_film_genre
AS
SELECT f.title AS `Film Name`, c.name AS Genre
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
JOIN sakila.film AS f ON fc.film_id = f.film_id;
```

- CREATE VIEW vw_film_genre AS - create the view with this name using the select after AS (OR REPLACE edits it if it already exists);
- the view is created in the current database, so run `USE sakila;` first or write `sakila.vw_film_genre`;
- ORDER BY inside the view is ignored when the outer query has its own, so order when you read it;

#### `` SELECT * FROM vw_film_genre ORDER BY `Film Name`; ``

- we can use it now as a table;

#### `DESCRIBE vw_film_genre;`

- shows info about the view / table columns;

#### `SHOW CREATE VIEW vw_film_genre;`

- shows info about the query created the view;

#### `DROP VIEW vw_film_genre;`

- delete the view only, the data in the tables stays;

---

> Course material (notebooks, scripts and datasets setup) is based on the SQL course by Ahmed Sami - [Big Data بالعربي](https://www.youtube.com/channel/UCFEnFy6vRzxYXslnY6mEweQ)
