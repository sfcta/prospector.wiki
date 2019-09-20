# Back-End Setup
The back-end setup of Prospector primarily involves installing PostgreSQL and PostgREST. Optionally, for improved performance and security, an NGINX reverse proxy can be setup in front of the database (PostgreSQL) and RESTful API (PostgREST). There are some script and config files in the repository (https://github.com/sfcta/prospector/tree/master/db-backend) if you would like to set this up on a Linux machine. Here is step-by-step setup process on Windows:

## 1. PostgreSQL
Download and install PostgreSQL for windows - https://www.enterprisedb.com/downloads/postgres-postgresql-downloads. The latest version (v11.5) should work well.
* During the installation process, you would have chosen a password for the superuser `postgres`.
* An user interface called `PgAdmin 4` would also be installed.
* Open `PgAdmin 4` post installation (this opens in a browser window) and connect to the PostgreSQL server (which is probably going to be detected automatically).
* Once the connection to server is established, you should see `Databases`, `Login/Group Roles`, and `Tablespaces` within it.
* Right-click on `Login/Group Roles` and create -> Login/Group Role... called `staff`. Set a password and choose options to generate the following definition of the user in SQL:
```sql
CREATE USER staff WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  CREATEDB
  CREATEROLE
  NOREPLICATION;
```
* You can use the `staff` login to perform most operations for Prospector.
* Also create a new role called `anon`. This will be used to access certain view via the RESTful API (PostgREST):
```sql
CREATE ROLE anon WITH
  NOLOGIN
  NOSUPERUSER
  INHERIT
  NOCREATEDB
  NOCREATEROLE
  NOREPLICATION;
```
* Create a new database called `prospector` and set the owner to `staff`:
```sql
CREATE DATABASE prospector
    WITH 
    OWNER = staff
    ENCODING = 'UTF8'
    LC_COLLATE = 'English_United States.1252'
    LC_CTYPE = 'English_United States.1252'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;
```
* At this point, it might be best to disconnect and reconnect to the PostgreSQL server as `staff`.
* Create a new Schema called `api` within `prospector`, make `staff` the owner, and grant usage privilege to `anon`:
```sql
-- DROP SCHEMA api ;

CREATE SCHEMA api
    AUTHORIZATION staff;

GRANT ALL ON SCHEMA api TO staff;

GRANT USAGE ON SCHEMA api TO anon;
```
* Create a new dummy table for testing purposes called `mytable`:
```sql
-- Table: api.mytable

-- DROP TABLE api.mytable;

CREATE TABLE api.mytable
(
    v1 "char",
    v2 "char"
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE api.mytable
    OWNER to staff;
```
* Create a new view of `mytable` in `api` schema called `mytable_view`:
```sql
-- View: api.mytable_view

-- DROP VIEW api.mytable_view;

CREATE OR REPLACE VIEW api.mytable_view AS
 SELECT mytable.v1,
    mytable.v2
   FROM api.mytable;

ALTER TABLE api.mytable_view
    OWNER TO staff;
```
* _**Important Note**_: the table `mytable` has been created in `api` schema just for testing purposes. In production, all the tables would be in separate schema(s) and only the views of them (required for visualization through Prospector) will be created in `Views` in `api` schema.

Now you are ready to move on to the next step of installing PostgREST!

## 2. PostgREST

## 3. NGINX