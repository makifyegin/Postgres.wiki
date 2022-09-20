![Postgres Icon](https://wiki.postgresql.org/images/3/30/PostgreSQL_logo.3colors.120x120.png "Postgres") 
> # Welcome to the Postgres wiki!

[Postgres Manuel Documentation](https://www.postgresql.org/docs/current/)
***


#### Login
`PSQL=“psql -X —-username=<username> —dbname=<dbname> —no-align —-tuples-only -c”`
`psql --username=<username> --dbname=<dbname>`

#### Wiev the existing database

`\l`

#### Create DataBase

`CREATE DATABASE <databasename>;`

#### Connect DataBase

`\c <databasename>`

#### CREATE TABLE

`CREATE TABLE <tablename()>;`

#### DISPLAY TABLE

`\d`

#### ADD COLUMN

`ALTER TABLE <tablename> ADD COLUMN <columnname> <colum_type>;`


#### ADD FOREIGN KEY existing column

`ALTER TABLE <table_name> ADD FOREIGN KEY(<column_name>) REFERENCES <reference_table_name>(<reference_column_name>);`

#### ADD COMPOSITE PRIMARY KEY for existing 2 columns.

`ALTER TABLE <table_name> ADD PRIMARY KEY(<column_name>, <column_name>);`

#### INSERT (ADD ROW) INSIDE THE TABLE

`INSERT INTO <table_name>(column_name) VALUES(<value_of_row>);`

#### INSERT (UPDATE 2 rows) INSIDE THE TABLE

`INSERT INTO <table_name>(<column_name_1>, <column_name_2>) VALUES(<value_1>, <value_2>);`



#### SELECT THE DATA

`SELECT <colum_name> or * FROM <table_name> WHERE <conditions>;`


#### DELETE TABLE TRUNCATE
If you have any foreign key in your table. You need to delete with other relatives table.

`TRUNCATE <table_name>;`
`TRUNCATE <table_name>, <table1_name>;`
`echo $($PSQL "TRUNCATE <table1_name>, <table2_name>, <table3_name>");`




