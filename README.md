# About

I have many years of experience working with data and was working with ‘Big Data’ before the term came into popular use. I also have extensive experience with high volume/low latency OLTP systems. I have repeatedly demonstrated the ability to create productized data processing applications that customers are happy to buy. I am currently in charge of promoting new aspects of Volt’s technology, in a role which spans Sales, Marketing and Engineering. I have four patents in the areas of distributed databases and database backups.

# Areas of Expertise

* Transaction processing: The design and deployment of sub-second OLTP systems that handle thousands of updates per second while providing low latencies and high availability.
* Big Data: Extensive experience designing and working with systems that handle billions of records and Terabytes of data each and every day. 
* Distributed databases, specifically error correcting conflict resolution algorithms and bandwidth efficient Active-Active systems. 
* World class high performance database design and performance tuning knowledge.
* Commercial application development in Java.

# Personal Attributes

* Pragmatic and creative problem solver with a proven track record of resolving situations involving multiple technologies and groups of people with differing objectives.
* Can understand every aspect of a complicated problem space simultaneously.
* Expertise in leading blue sky projects that involve leading edge technology while maintaining a business perspective.
* Experience leading global specialist teams effectively and efficiently.

# Links

* [LinkedIn](https://www.linkedin.com/in/srmadscience)
* [PersonalWebSite](https://www.rolfe.ie/)
* [Substack](https://srmadscience.substack.com/)

# Interesting repositories

Over time I've accumulated well over 100 repos. The more interesting public ones are below.

## MCP DB Wizard / OrindaBuild

The product now known as "MCP Db Wizard" was launched as "OrindaBuild" in 2003.

When I moved back to Ireland from America I wrote and sold a product called "OrindaBuild", subsequently renamed "JDBCWizard".
I wrote it over the course of a
year after moving back from the US to Ireland. It was a 100% proprietary product delivered via a Windows Installer. 
While it saw a reasonable degree of commercial success, it didn't take off and I moved on to other things. 
It looks at stored procedure definitions in an Oracle database, and writes all the Java code needed to run them. This 
isn't benign or simple, as Oracle's JDBC implementation allows you to pass multiple different kinds of complex objects
back and forth, but the resulting API is a nightmare. Which is why I automated it. While I sold the product to some well 
known businesses, I eventually moved on to other things.

23 years later the industry had seen big changes. Two of them matter for our purposes:

* LLMs have resulted in the cost of writing software plummeting
* MCP means that LLMs now need to interact with legacy Oracle databases.

It turns out the OrindaBuild code base is really, really good at this, and has already solved problems that are
really hard to solve with an LLM coding assistant.

[MCP DB Wizard](https://mcpdbwizard.com/) is available as an [open source docker image](https://github.com/srmadscience/mcpdbwizard-open/releases), with enterprise features such as auditing, logging and metrics being
chargeable.

It started with Oracle, and now also supports PostgreSQL and MariaDB.

* [mcpdbwizard-open](https://github.com/srmadscience/mcpdbwizard-open) Open source code base: an Oracle MCP server with no run-sql tool, just generated tools for the PL/SQL, tables and tested SQL you choose
* [mcpdbwizard-demo](https://github.com/srmadscience/mcpdbwizard-demo) A demo Oracle schema for MCP DB Wizard
* [mcpdbwizard-postgres](https://github.com/srmadscience/mcpdbwizard-postgres) MCP DB Wizard for PostgreSQL: Docker image and release notes
* [mcpdbwizard-demo-postgres](https://github.com/srmadscience/mcpdbwizard-demo-postgres) A demo PostgreSQL schema
* [mcpdbwizard-mariadb](https://github.com/srmadscience/mcpdbwizard-mariadb) MCP DB Wizard for MariaDB: Docker image and release notes
* [mcpdbwizard-demo-mariadb](https://github.com/srmadscience/mcpdbwizard-demo-mariadb) A demo MariaDB schema

Below are some JDBCWizard related examples.

* [jdbcwizard-pub](https://github.com/srmadscience/jdbcwizard-pub) Public utility library for JDBCWizard. This code contains useful functionality for working with Oracle, JDBC and PL/SQL
* [jdbcwizard-demo-code](https://github.com/srmadscience/jdbcwizard-demo-code) Examples of code generated for the built in demo.

## Volt Active Data

At Volt Active Data I am the authority on how to use the product in the real world. This 
involves writing large quantities of Volt centric code.

### Sandboxes and benchmark code

This is publicly available code that's used for demos and frequently benchmarks.

* [voltdb-charglt](https://github.com/srmadscience/voltdb-charglt) Charging Demo: A non-trivial telco focused Volt Active Data example
* [voltdb-tatpbenchmark](https://github.com/srmadscience/voltdb-tatpbenchmark) A VoltDB implementation of "Telecom Application Transaction Processing" benchmark
* [volt-tpcc-sandbox](https://github.com/srmadscience/volt-tpcc-sandbox) TPCC implementation.
* [voltdb-subway](https://github.com/srmadscience/voltdb-subway) Sandbox based on real Transport For London data set
* [voltdb-javacache-sandbox](https://github.com/srmadscience/voltdb-javacache-sandbox) A sandbox application for a VoltDB JSR107 implementation.
* [voltdb-simbox-with-rules](https://github.com/srmadscience/voltdb-simbox-with-rules) Simbox demo with DML driven rule engine
* [voltdb-simbox](https://github.com/srmadscience/voltdb-simbox) Simbox detection sandbox
* [voltdb-policysandbox](https://github.com/srmadscience/voltdb-policysandbox) A Sandbox Policy Implementation for VoltDB
* [voltdb-cvmsandbox](https://github.com/srmadscience/voltdb-cvmsandbox) Customer Value Management Sandbox
* [voltdb-aggdemo](https://github.com/srmadscience/voltdb-aggdemo) A demonstration of how VoltDB can be used for the kind of streaming aggregation tasks common in Telco
* [volt-aggdemo-voltsp](https://github.com/srmadscience/volt-aggdemo-voltsp) Demo of Volt's new stateless processing functionality
* [voltdb-iotcars](https://github.com/srmadscience/voltdb-iotcars) A voltDB IOT sandbox for matching electric cars with chargers and using a prepaid phone to pay


### XDCR Examples 

"XDCR" stands for "Cross Data Center Replication", also known as "Active-Active"
* [voltdb-xdcr-aware-client](https://github.com/srmadscience/voltdb-xdcr-aware-client)  Client that can switch XDCR clusters if needed.
* [voltdb-xdcrchargingdemo](https://github.com/srmadscience/voltdb-xdcrchargingdemo) Version of charging demo that has changes needed to work in an XDCR universe.

### General Examples 

* [voltdb-h2o-mojo-demo](https://github.com/srmadscience/voltdb-h2o-mojo-demo) A demonstration of how to use H2O's MOJOs in VoltDB
* [voltdb-task-and-migrate-demo](https://github.com/srmadscience/voltdb-task-and-migrate-demo) A demo of Volt's scheduled tasks and MIGRATE functionality.
* [voltdb-rules](https://github.com/srmadscience/voltdb-rules) A prototype rules engine.
* [voltdb-nwaysettlement](https://github.com/srmadscience/voltdb-nwaysettlement) N Way Settlement with compound procs example
* [volt-flightcache](https://github.com/srmadscience/volt-flightcache) A example of how to use Volt compound procedures for rapid lookup of flight data
* [volt-timeseries](https://github.com/srmadscience/volt-timeseries) Prototype time series data handling
* [volt-simple-kafka](https://github.com/srmadscience/volt-simple-kafka) A simple Kafka demo for Volt Active Data
* [volt-vlmc2](https://github.com/srmadscience/volt-vlmc2) Example code for tracking interbank exposure. 
* [volt-vlmc](https://github.com/srmadscience/volt-vlmc) Example code for tracking interbank exposure.
* [volt-secure-tokens](https://github.com/srmadscience/volt-secure-tokens) Simple demo to show how volt can be used to provide secure tokens
* [voltdb-clite](https://github.com/srmadscience/voltdb-clite) A simplistic sandbox charging demo.
* [binarydiff](https://github.com/srmadscience/binarydiff) This repository contains FastAndRuthlessDiffImpl, which is used to reduce network bandwidth when working with byte[] objects that are being changed slightly by a client before being sent back to a server.
* [smartdenserank](https://github.com/srmadscience/smartdenserank) A Dense Rank leaderboard example.
* [volt-activeSD101](https://github.com/srmadscience/volt-activeSD101) Tutorials for moving Kafka workloads to Volt Active Data

### Volt Utilities

* [voltseconvert](https://github.com/srmadscience/voltseconvert) VoltSeConvert is used to do a crude, once-off conversion from Oracle or TimesTen to VoltDB
* [voltseconvertoracleexample](https://github.com/srmadscience/voltseconvertoracleexample) An example of VoltSeConvert in use
* [voltdb-autojar](https://github.com/srmadscience/voltdb-autojar) Builds and loads a JAR file for procedure classes with the "@IsAVoltDBProcedure" annotation. 
* [voltdb-schemabuilder](https://github.com/srmadscience/voltdb-schemabuilder) Utility to create and load procedure JAR files
* [VoltSeUtils](https://github.com/srmadscience/VoltSeUtils) Core utility classes for VoltDB SE

### Examples of LRU Cache Code

Volt is an in memory DB. Usually not a problem, but if it is I implemented a prototype LRU cache framework.

* [lrucache_client](https://github.com/srmadscience/lrucache_client)
* [lrucache_client_cassandra](https://github.com/srmadscience/lrucache_client_cassandra)
* [lrucache_client_oracle](https://github.com/srmadscience/lrucache_client_oracle)
* [lrucache_client_postgres](https://github.com/srmadscience/lrucache_client_postgres)
* [lrucache_sdk](https://github.com/srmadscience/lrucache_sdk)
* [lrucache_server](https://github.com/srmadscience/lrucache_server)

### Examples of generated code to call TMForum APIs

[TMForum](https://www.tmforum.org/oda/open-apis/) is a telco industry body that defines standard APIs 
for the many different API calls used in the mobile phone network. I have written code that takes the 
public API definitions and generates stub Volt code to support them. This code is in a private repo, but 
examples of generated code for [TMF654 - Prepay Balance Management](https://www.tmforum.org/resources/standard/tmf654-prepay-balance-management-api-user-guide-v4-0-0/)
are in the public repos below.

* [TMF654-PrepayBalance-v4.0.0-client](https://github.com/srmadscience/TMF654-PrepayBalance-v4.0.0-client)
* [TMF654-PrepayBalance-v4.0.0-server](https://github.com/srmadscience/TMF654-PrepayBalance-v4.0.0-server)
* [TMF654-PrepayBalance-v4.0.0-volt](https://github.com/srmadscience/TMF654-PrepayBalance-v4.0.0-volt)


### YCSB

* [volt-run-ycsb](https://github.com/srmadscience/volt-run-ycsb) Runs a YCSB benchmark on Volt, assuming AWS

### Other Code

* [addToDeploymentDotXml](https://github.com/srmadscience/addToDeploymentDotXml)
* [binarydiff](https://github.com/srmadscience/binarydiff)

## Telco Charging Demo and Benchmark

Charglt is a realistic telco charging workload: users with balances, sessions reserving and reporting usage, and
credit top-ups. I wrote it originally for Volt Active Data, and as a side project have since implemented it on
SingleStore, Redis, MongoDB, PostgreSQL, Databricks Lakebase, Oracle, Aerospike, MySQL and MariaDB. Note that only Volt has been
tested at scale, as each one would run up an AWS bill to properly test.

* [voltdb-charglt](https://github.com/srmadscience/voltdb-charglt) Charging Demo: A non-trivial telco focused Volt Active Data example. The original, and where the benchmark is documented.
* [aerospike-charglt](https://github.com/srmadscience/aerospike-charglt) Aerospike implementation of Charglt
* [lakebase-charglt](https://github.com/srmadscience/lakebase-charglt) Databricks Lakebase implementation of Charglt, with transactions exported to Delta and credits applied back from Databricks
* [mariadb-charglt](https://github.com/srmadscience/mariadb-charglt) MariaDB implementation of Charglt
* [mongodb-charglt](https://github.com/srmadscience/mongodb-charglt) MongoDB implementation of Charglt
* [mysql-charglt](https://github.com/srmadscience/mysql-charglt) MySQL implementation of Charglt
* [oracle-charglt](https://github.com/srmadscience/oracle-charglt) Oracle implementation of Charglt
* [postgres-charglt](https://github.com/srmadscience/postgres-charglt) PostgreSQL implementation of Charglt
* [redis-charglt](https://github.com/srmadscience/redis-charglt) Redis implementation of Charglt
* [s2-charglt](https://github.com/srmadscience/s2-charglt) SingleStore implementation of Charglt

## FAA Flight Data Demos

A Grafana application built on ten years of publicly available FAA flight and weather data (about 68 million flights
and 42 million weather reports). It was written for ClickHouse and then ported, with the same data, tables and
dashboards, to the other analytic databases below. Each port documents what had to change and why.

* [clickhouse-faadata-demo](https://github.com/srmadscience/clickhouse-faadata-demo) The original ClickHouse / Grafana version
* [bigquery-faadata-demo](https://github.com/srmadscience/bigquery-faadata-demo) Google BigQuery port
* [databricks-faadata-demo](https://github.com/srmadscience/databricks-faadata-demo) Databricks port, which runs on the Free Edition
* [snowflake-faadata-demo](https://github.com/srmadscience/snowflake-faadata-demo) Snowflake port (complete, but not yet run against a live Snowflake account)

## Home IOT

I got fed up with the lack of a countdown timer on my Bosch dishwasher, so I [implemented one](https://www.linkedin.com/posts/srmadscience_mqtt-at-home-for-fun-and-profit-i-have-activity-7425472798124523521-Yu3g?utm_source=share&utm_medium=member_desktop&rcm=ACoAAABZpVsBZ3JZV_O5Q_nBmZtQXy3bpIGlQK8) using a Raspberry Pi and an ePaper display

* [bosch-dishwasher-control](https://github.com/srmadscience/bosch-dishwasher-control) An example of reading MQTT data from a bosch dishwasher and updating an ePaper sign.
* [hcpy-hacked](https://github.com/srmadscience/hcpy-hacked) - A not very good tweak of HCPY. First up against the wall when the refactoring comes...
* [tapo-smart-plugs-to-postgres](https://github.com/srmadscience/tapo-smart-plugs-to-postgres) - Loads readings from Tapo smart plugs into Kafka and then Postgres

## CrateDB

* [CrateDB Explore](https://github.com/crate/cratedb-explore) - A repo supporting [CrateDB's scenarios](https://cratedb.com/) for web site users who want to try the product.
* [crate-germanweather-javaexample](https://github.com/srmadscience/crate-germanweather-javaexample) - A Java example for CrateDB's German weather data set
* [generic-cratedb-mcp](https://github.com/srmadscience/generic-cratedb-mcp) - A simple example of using an MCP server to interact with CrateDB
* [Linksys Velop Watcher](https://github.com/srmadscience/linksys-velop-watcher) - An application to extract as much data as possible out of my misbehaving Linksys Velop mesh network.

## Other

* [filewrangling-utils](https://github.com/srmadscience/filewrangling-utils) Utility classes for fixing flat files
* [claude-weather](https://github.com/srmadscience/claude-weather) Downloads weather radar for Dublin every 15 minutes


