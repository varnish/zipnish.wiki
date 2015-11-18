Zipnish how to's
=================

------

Prerequisites
-------------
Zipnish runs on top of Varnish, currently - the Varnish supported version is 4. Data storage is based on MySQL, therefore a running instance of a MySQL server will be required.

If you are running Zipnish straight from the source code, a few packages will be required, use PIP to have them installed:
 
  - simplemysql
  - mysql-python
  - mysql-connector-python
  - crochet (twisted included)
  - tabulate
  - flask
  - flask-sqlalchemy
  - flask-script


In addition, the following libraries are also required:

- python-dev
- libmysqlclient-dev (Debian/Ubuntu)

Required Configuration
---------------------

####MySQL configuration
A MySQL database is required for both the LogReader and UI components. Its main purpose is to store specific data fetched from Varnishlog. Install an instance of a MySQL server and create a user along with a database for it.

*Example:*
```sql
CREATE USER 'microservice'@'localhost' IDENTIFIED BY 'PassWord';
CREATE DATABASE microservice;
GRANT ALL PRIVILEGES ON microservice.*  TO 'microservice'@'localhost';
```

The tables schema is to be found under the following path in the source code: 
> **Path:** /zipnish/provisioning/roles/mysql-server/files/schema.sql 

Run this schema file in the MySQL context in order to ensure the correct table structure.

*Example:*

```sh
$ mysql -u microservice -p microservice < schema.sql
```
#### LogReader configuration.
The LogReader component has a set of several required settings in order to be it fully functional. By default, these settings will be found either under:
> **Path:** /etc/zipnish/zipnish.cfg; or in the local default.cfg; 

A brief description for each of these settings is given in the config file.

*Example:*
```ini
[Database]
# Db settings for the MySql connection.
# LogReader stores varnishlog data in its own db.

# MySql host
host = 127.0.0.1

# Database name
db_name = microservice

# User name
user = microservice

# Password
pass = PassWord

# Connection keep-alive
keep_alive = true

# Truncate tables
truncate_tables = false

[Cache]
# Defines which cache to fetch logs from.
# Name of the cache (same value sent via the -n argument)
# name = demo

[Sync]
# Sleep time when while asking for varnish log. (in seconds).
splay = 0.5

[Log]
# Path to the LogReader logfile.
log_file = /var/log/zipnish/zipnish.log

# Valid log_levels are: DEBUG, INFO, WARNING, ERROR
log_level = DEBUG
```

####UI configuration.

Zipnish is bundled with an UI which will generate graphs displaying how each of the microservice requests have performed. A few settings are required here as well, the UI needs to point to the same MySQL database as the LogReader, as they will share the same data. The following are required as environmnet variables: *DB_HOST*, *DB_PORT*, *DB_USER*, *DB_PASS*, *DB_NAME*.

*Example:*

```sh
$ export DB_HOST=localhost
$ export DB_USER=microservice
$ export DB_PASS=PassWord
$ export DB_NAME=microservice
```

How does Zipnish become aware of the existing microservices?
------------------------------------------------------------


In order to have your Microservices integrated in the Zipnish environment, a few changes are required on both parties: Varnish and the Microservices.

##### Varnish changes:

- All your Microservice nodes need to be declared as backends in the vcl configuration.
- The vcl_recv() needs to return a pass.

*Example:*

```vcl
    vcl 4.0;
    
    backend DemoMicroservice {
        .host = "127.0.0.1";
        .port = "9999";
    }
    
    sub vcl_recv {
    	return (pass);
    }
```

##### Microservice changes:

- On the application side, a couple of http headers are required to be added on the requests.
- Headers: *X-Varnish-Trace*,  *X-Varnish-Parent*
- Since all requests go through Varnish, they will further be picked up by Varnishlog while LogReader fetches its own data from Varnishlog.
- The main purpose of these headers is to establish the hierarchy among requests.        	

An example on how to set these headers can be found under:
>**Path:** /zipnish/log-reader/test/server.py; 

A very naive web-server, used for testing, adds these headers while handling GET requests. It is of a similar manner that your application should add these headers as well.

Run the LogReader
----------------

When running from the source code, the LogReader is started by running the *app.py* script located under:

>**Path:** /zipnish/log-reader.

 
Run the UI
----------

When running from the source code, the UI will run on your local machine on port *5000*, unless otherwise specified. Before running it, make sure that its configuration points to the correct MySQL setup. 

Example:
```sh
$ python manage.py runserver
```

Zipnish tests
-------------

Currently there are only a few tests available that will validate log data parsing, storage and request timings. The test does not expose any config file, thus the configuration for the MySQL database needs to be done in the *log_test.py* file.

While running, a few requests will be issued against Varnish, Varnishlog will generate log data related to these requests. The LogReader will fetch the Varnishlog data, parse it and extract strictly data that it’s interesting for it self. Stored data and their timings will be compared against random timings which are known in before-hand.



