Connection Guide
=====================================

pgAdmin
=====================================
1. Download & install *Postgres 9.5*
2. Download & install *pgAdmin III*
3. Launch *pgAdmin* 
4. Click on the `Add connection to a server` button
5. Fill in the following parameters:
 - *Name*: <choose_a_server_name>
 - *Host*: `10.11.12.21`
 - *Port*: `5432`
 - *Maintenance DB*: `postgres`
 - *Username*: `developer`
 - *Password*: <password_you_were_given>
6. Click `OK`
7. Double click on the server field on the side navigation
8. A prompt for the password should pop up if you haven't stored that password
 
PHPStorm
=====================================
This is a basic postgres connection. You will need to have postgres and PHPStorm or a similar Jetbrains tool installed on your computer for this to work.

1. clicking database on the right side of your computer screen

2. clicking the '+' sign
3. hovering over the data source and selecting postgres sql
4. After this, you can enter in the details as follows:
- Host: 10.11.12.21
- Port: 5432
- Database: postgres
- User: postgres
- Password: (refer to other documentation for actual password)
5. Click test connection
6. If your connection is good, then proceed.
- If the connection failed
 a. review the connection settings and make sure they are correct
 b. make sure you are connected to the Marist WAN
7. click the 'schemas tab' and select all of the appropriate schemas.
8. You may also get a warning message asking you to import database drivers. If this occurs,
click the button to import the database drivers.


