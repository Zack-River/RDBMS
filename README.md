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

### Functions and Variables

```sql
-- date functions
SELECT ADDDATE('2022-12-08', 24) AS dating;      -- add 24 days to a specific date
SELECT
    ADDDATE(CURDATE(), 24),
    DAY(CURDATE()),
    DAYNAME(CURDATE()),
    MONTH(CURDATE()),
    MONTHNAME(CURDATE());

-- string functions
SELECT CONCAT_WS(' ', 'my', 'name', 'is', 'Z');          -- concat with separator of ' '
SELECT LENGTH(CONCAT_WS(' ', 'my', 'name', 'is', 'Z'));  -- inner then outer
SELECT LOWER('AhMeD');
SELECT LEFT('123456789', 3);                              -- 123 => first 3 chars from the left
SELECT RIGHT('123456789', 3);                             -- 789 => last 3 chars from the right
SELECT SUBSTR('123456789', 3, 8);                         -- 3456789 => start at char no.3 and take up to 8 chars
SELECT TRIM('   X   Y    ');                              -- 'X   Y' => remove the spaces at the start and end only
SELECT TRIM(LEADING 'x' FROM 'xbarx');                    -- barx => remove the x from the start
SELECT TRIM(TRAILING 'x' FROM 'xbarx');                   -- xbar => remove the x from the end
SELECT TRIM(BOTH 'x' FROM 'xbarx');                       -- bar  => from both the start and end

-- logic functions
SELECT TRUE, FALSE;                                       -- 1 , 0
SELECT 'b' IN ('a', 'b', 'c');                            -- 1 => check if it is in the list
SELECT 'b' NOT IN ('a', 'b', 'c');                        -- 0 => check if it is not in the list
SELECT INSTR('abcdefg', 'f') > 0;                         -- 1 => position of 'f' is 6, so it contains it
SELECT INSTR('abcdefg', 'x') > 0;                         -- 0 => position 0 means not found
SELECT ISNULL(NULL);                                      -- 1 => is NULL a NULL? :)
SELECT ISNULL(1/0);                                       -- 1 => dividing by 0 gives NULL
SELECT ISNULL('');                                        -- 0 => empty string is not NULL
SELECT 5 BETWEEN 1 AND 10;                                -- 1 => is 5 between 1 and 10? (both ends included)
SELECT IF(5 > 4, 'TRUE', 'FALSE');                        -- if 5 > 4 return 'TRUE' else return 'FALSE'
```

- SUBSTR(str, start, length) - the third value is the length not the end position;
- TRIM only removes from the start and end, the spaces in the middle stay;
- INSTR returns the position (1 = first char) and 0 if not found, so compare it with `> 0`;
- NULL is not the same as an empty string or 0;

#### User variables

```sql
SET @var5 := 5;                      -- set the value of var5 to 5
SET @vara = 'a';                     -- set the value of vara to 'a'
SELECT @var5, @vara, @var10 := 10;   -- 5 , a , 10 => @var10 gets its value inside the select
SELECT @var11 = 11;                  -- NULL => comparison operator not assign, and @var11 was never set
```

- `@name` variables live only in the current session (connection) and a variable nobody set is NULL;
- `:=` assigns in any place, while `=` only assigns after SET and compares everywhere else;
- assigning with `:=` inside SELECT is deprecated in mysql 8, better to use SET or `SELECT ... INTO @var`;

### SELECT from tables

```sql
SELECT actor_id FROM sakila.actor LIMIT 10;
SELECT COUNT(actor_id) FROM sakila.actor;
SELECT * FROM sakila.actor LIMIT 10;
SELECT actor_id, first_name FROM sakila.actor LIMIT 10;
SELECT DISTINCT first_name FROM sakila.actor;           -- remove the duplicated values

SELECT DISTINCT
    CONCAT_WS('*', LEFT(first_name, 1), RIGHT(first_name, 1)) AS initials
FROM sakila.actor
ORDER BY initials
LIMIT 20;

SELECT *, '🤷' AS emoji FROM sakila.actor LIMIT 5, 10;           -- add a constant column
SELECT *, CURDATE() AS fetch_date FROM sakila.actor LIMIT 5, 10; -- add a calculated column

TABLE sakila.actor;                                              -- same as SELECT * FROM sakila.actor
```

- `LIMIT 5, 10` => skip the first 5 rows and pick 10 (LIMIT offset, count) same as `LIMIT 10 OFFSET 5`;
- InnoDB stores the rows ordered by the primary key (or by a hidden row id if there is no primary key => the input order), but the order is **never guaranteed** unless you use ORDER BY;
- AS gives a column a name (alias);

#### ORDER BY

```sql
SELECT * FROM sakila.actor
ORDER BY first_name, last_name;                          -- ASC is the default, add DESC to reverse

SELECT actor_id, first_name FROM sakila.actor LIMIT 5, 10;
SELECT actor_id, first_name FROM sakila.actor LIMIT 50, 10;
```

#### UNION

- combine the result of 2 or more statements that have the same number of columns (with compatible types);

```sql
(SELECT actor_id, first_name FROM sakila.actor LIMIT 5, 10)
UNION                                                    -- removes the duplicated rows
(SELECT actor_id, first_name FROM sakila.actor LIMIT 50, 10);
-- UNION ALL keeps the duplicated rows and it is faster
```

### WHERE clause

```sql
SELECT * FROM sakila.film_text;
SELECT * FROM sakila.film_text WHERE film_id < 10;                    -- any film its id less than 10
SELECT * FROM sakila.film_text WHERE film_id BETWEEN 16 AND 90;       -- film its id between 16 and 90
SELECT * FROM sakila.film_text WHERE LENGTH(title) < 10;              -- any film its title length less than 10
SELECT * FROM sakila.film_text WHERE title LIKE 'Ar%';                -- any film starts with Ar
SELECT * FROM sakila.film_text WHERE title LIKE 'Ar%' AND film_id < 38;
SELECT * FROM sakila.film_text WHERE LOCATE('drama', description) > 0; -- any film that has the word drama in the description
```

- LIKE wildcards: `%` any number of chars, `_` exactly 1 char;

### Prepared Statements

- save a query under a name to reuse it with different values, the engine parses it once and the `?` is replaced by the value on each execution (safe against sql injection);

```sql
PREPARE sql_stmt FROM 'SELECT * FROM sakila.film_text WHERE title LIKE "Ar%" AND film_id < ?';
SET @id = 38;                       -- set the value 38 to the variable id
EXECUTE sql_stmt USING @id;         -- execute using the variable as the value of the ?

PREPARE sql_stmt FROM 'SELECT * FROM sakila.film_text WHERE title LIKE ? AND film_id < ?';
SET @text := 'Ar%';
SET @id = 38;
EXECUTE sql_stmt USING @text, @id;  -- values are used by order

DEALLOCATE PREPARE sql_stmt;        -- remove it when finished
```

- a prepared statement lives only in the current session, and the values must be passed in variables (@);

### GROUP BY

- ***aggregate function:*** `a function that returns only 1 value about each group of given data like AVG, COUNT, SUM, MIN, MAX`

```sql
SELECT * FROM sakila.rental;                                 -- print all columns in the rental table
SELECT customer_id, rental_id FROM sakila.rental;            -- customer and rental id for each row

-- the customer id and the count of all his rentals
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id;

-- same but ordered by the customer id descending (the default is ascending)
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id
ORDER BY customer_id DESC;

-- the customer id and his rentals count ordered by the rentals count descending
SELECT customer_id, COUNT(rental_id)
FROM sakila.rental
GROUP BY customer_id
ORDER BY COUNT(rental_id) DESC;

-- the customer id and the total he paid ordered by the highest total
SELECT customer_id, SUM(amount)
FROM sakila.payment
GROUP BY customer_id
ORDER BY SUM(amount) DESC;
```

#### HAVING

```sql
-- the customer id and his total payments, only the ones with total more than 150
SELECT customer_id, SUM(amount)
FROM sakila.payment
GROUP BY customer_id
HAVING SUM(amount) > 150
ORDER BY SUM(amount) DESC;
```

- HAVING filters the groups after the grouping and the calculation;
- WHERE filters the raw rows before the grouping, so it can't use an aggregate function like SUM;
- order of writing: SELECT => FROM => WHERE => GROUP BY => HAVING => ORDER BY => LIMIT;

### JOINS

`combine data linked by a key but lives in 2 or more different tables`

```sql
SELECT category_id FROM sakila.category;                       -- category ids
SELECT film_id, category_id FROM sakila.film_category;         -- films and category ids
```

| Join | Returns | NULLs |
| ---- | ------- | ----- |
| INNER JOIN | only the rows that match in both tables | no unmatched rows |
| LEFT JOIN | all the left table + the matches from the right | right columns when no match |
| RIGHT JOIN | all the right table + the matches from the left | left columns when no match |
| FULL OUTER JOIN | all the rows of both tables | both sides when no match |
| CROSS JOIN | every row of the left with every row of the right | none |

#### 01. Inner Join (default)

- records that match between the 2 tables, a row without a match in the other table is dropped;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
INNER JOIN sakila.film_category fc
ON c.category_id = fc.category_id;

-- OR
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
JOIN sakila.film_category fc            -- INNER is the default so it can be skipped
USING (category_id);                    -- same as ON while both columns have the same name

-- more than 2 tables
SELECT f.title AS Title, c.name AS Genre
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
JOIN sakila.film AS f ON fc.film_id = f.film_id
ORDER BY LEFT(f.title, 1), c.category_id ASC;

-- join + group by
SELECT c.name AS Genre, COUNT(fc.film_id) AS `Count`
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
GROUP BY Genre
ORDER BY COUNT(fc.film_id) DESC;
```

#### 02. Left Join

- order matters as what got written first is the left;
- print all the data in the left table and the data that matches from the right table;
- if a row on the left has no match on the right, its right columns stay NULL;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
LEFT JOIN sakila.film_category fc
USING (category_id);

-- OR (same result)
SELECT fc.film_id, c.category_id, c.name
FROM sakila.film_category fc
RIGHT JOIN sakila.category c
USING (category_id);

-- the NULLs show up when there is no match: films that are not in any inventory
SELECT f.film_id, f.title
FROM sakila.film f
LEFT JOIN sakila.inventory i USING (film_id)
WHERE i.inventory_id IS NULL;
```

#### 03. Right Join

- order matters as what got written last is the right;
- print all the data in the right table and the data that matches from the left table;
- if a row on the right has no match on the left, its left columns stay NULL;

```sql
SELECT fc.film_id, c.category_id, c.name
FROM sakila.category c
RIGHT JOIN sakila.film_category fc
USING (category_id);

-- OR (same result)
SELECT fc.film_id, c.category_id, c.name
FROM sakila.film_category fc
LEFT JOIN sakila.category c
USING (category_id);
```

#### 04. Full Outer Join

- union of both tables: all the rows of the left and all the rows of the right, matched ones are joined together;
- the rows with no match get NULL on the other side (can have NULL values from both sides);
- mysql doesn't support FULL OUTER JOIN, so we do a LEFT JOIN then UNION then a RIGHT JOIN (UNION removes the matched rows that appear in both);

```sql
SELECT category_id, c.name, fc.film_id
FROM sakila.category c
LEFT JOIN sakila.film_category fc USING (category_id)
UNION
SELECT category_id, c.name, fc.film_id
FROM sakila.category c
RIGHT JOIN sakila.film_category fc USING (category_id);
```

- with USING write the column name without the table name (`category_id` not `c.category_id`) or the right-only rows will show NULL in it;

#### 05. Cross Join

- product of each row in the left table with all the rows in the right table, no ON or USING needed;
- the result rows = left rows * right rows;

```sql
SELECT c.name AS category, l.name AS language
FROM sakila.category c
CROSS JOIN sakila.language l;           -- 16 categories * 6 languages = 96 rows
```

### Views

- a saved query that we use like a table (Data Definition Language - DDL);
- reusability: write the long query once and call it by name;
- abstract the table structure by giving access to the view instead of the actual table:
  1. you are hiding the actual schema from the developer (security);
  2. flexibility to modify the table structure without causing any failure on the developer side, keep the same names and structure of the view but point it to the new form;
- a normal view doesn't store the data or a faster plan, it just runs the saved query each time (so no performance gain);

```sql
CREATE OR REPLACE VIEW vw_film_genre
AS
SELECT f.title AS `Film Name`, c.name AS Genre
FROM sakila.category AS c
JOIN sakila.film_category AS fc ON fc.category_id = c.category_id
JOIN sakila.film AS f ON fc.film_id = f.film_id;

SELECT * FROM vw_film_genre ORDER BY `Film Name`;   -- we can use it now as a table, order it when you read it
DESCRIBE vw_film_genre;                             -- info about the view columns
SHOW CREATE VIEW vw_film_genre;                     -- the query that created the view
DROP VIEW vw_film_genre;                            -- delete the view (not the data)
```

- run `USE sakila;` first or write `sakila.vw_film_genre` as the view is created in the current database;
- ORDER BY inside the view is ignored when the outer query has its own, so order when you read it;

---

> Course material (notebooks, scripts and datasets setup) is based on the SQL course by Ahmed Sami - [Big Data بالعربي](https://www.youtube.com/channel/UCFEnFy6vRzxYXslnY6mEweQ)
