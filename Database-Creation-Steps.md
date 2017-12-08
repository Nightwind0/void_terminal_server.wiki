After building the server, install PostgreSQL 9 or newer.
Then, follow these steps:

1. Add a database "void"
	1. Become the user "postgres"
	2. createdb void
2. Create user "void" (as postgres)
	1. createuser void
	2. psql void
	3. alter user void with password _your password here_
	4. grant all on database void to void;
3. Run the create_database.sql using (psql void) as postgres user
   psql void
   \i create_database.sql
4. Add a line "local void void             password" before all other lines in your pg_hba.conf
