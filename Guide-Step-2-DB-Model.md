
# Telosys User Guide - Step #2 - DB Model

Ensure your home directory is defined and the project has been initialized

### Configure your database

Edit the  **`databases.dbcfg`** file to define a new database configuration.

Launch the external editor with the **`edb`** (Edit DB) command or if you are in your prefered editor (Atom, VSCode, etc) just open the **`databases.dbcfg`** file.

In the **`databases.dbcfg`** XML file just add a new **`<db>`** tag with all the expected information.

For each database you must define the following attributes : 
* **`id`** that identifies the database 
* **`name`** the database name 
* **`driver`** the JDBC driver class name 
* **`url`** the JDBC URL to access the database
and the following JDBC properties ( in a **`<property>`** tag )
* property name **`user`** the database user 
* property name **`password`** the database user's password
* if necessary any other JDBC specific properties required by your database

 



### Generate your model


