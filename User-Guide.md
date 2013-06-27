## Setup

### Code structure

The NADEEF release has the code structure described as below:

```
	- .                     - NADEEF root directory
	|- console              - source code for the NADEEF console
	|- core                 - source code for the NADEEF core
	    |- datamodel        - datamodel in the core, it contains the entities used in NADEEF e.g. cell, tuple
	    |- exception        - exception defined in NADEEF
	    |- pipeline         - NADEEF pipeline/operator implementation
	    |- util             - utility code for NADEEF core
	|- ruleext              - extension for abstract rule, currently it has FD and CFD implementation
	|- test                 - NADEEF test code
	|- tools                - common utility code for NADEEF
	|- vendors              - 3rd party libraries (e.g. JUnit, postgres JDBC driver)
	|- out                  - output directory (also the default location of nadeef.jar)
	|- nadeef.bat           - start script for windows
	|- nadeef.sh            - start script for mac and *nix
	|- nadeef.conf          - NADEEF configuration file
```

## Build NADEEF from scratch

### Prerequisite

To be able to run and compile NADEEF user needs to have the following software installed.
* "JDK 1.7+":http://www.oracle.com/technetwork/java/javase/downloads/index.html
* "Apache Ant 1.8.2+":http://ant.apache.org/
* "Postgres SQL 9.2+":http://www.postgresql.org/download/

### Compile

The build script is in the root folder named +build.xml+, to do a full compile user can use the command
```
    ant all
```

There are also other commands available and user can find the details in the +build.xml+ file.

## Configuration

The configuration is NADEEF is based on the configuration file +nadeef.conf+. A sample of configuration file is shown below

```json
{
    "database" : {
        "url" : "localhost/unittest",
        "username" : "tester",
        "password" : "tester",
        "type" : "postgres"
    },
    
    "general" : {
    	"maxIterationNumber" : 5
    },

    "ruleext" : {
        "fd" : "qa.qcri.nadeef.ruleext.FDRuleBuilder",
        "cfd" : "qa.qcri.nadeef.ruleext.CFDRuleBuilder"
    }
}
```

The configuration file tells the following information of your NADEEF system.
* database: The place where NADEEF metadata is stored (e.g. violation).
    + url: dataabse url
    + username: user name
    + password: password
    + type: the type of the database, e.g. Postgres (currently only Postgres is supported).

* general
    + maxIterationNumber: set the maximum detection iteration number.

* ruleext
    + fd: plugin for FD rule implementation.
    + cfd: plugin for CFD rule implementation.

## Start NADEEF

### Start NADEEF console

Once NADEEF is compiled user can start NADEEF console via command +nadeef.sh+ (on Windows it is +nadeef.bat+). A successful start of NADEEF console is shown as below

```
   _  __        __        _____
  / |/ /__ ____/ /__ ___ /   _/
 /    / _ `/ _  / -_) -_)   _/
/_/|_/\_,_/\_,_/\__/\__/ __/
Data Cleaning solution (Build null, using Java 1.7.0_07).
Copyright (C) Qatar Computing Research Institute, 2013 (http://da.qcri.org).

Type 'help' to see what commands we have.

Your NADEEF started in 1004 ms.
:>
```

NADEEF console is the interactive console where user can start NADEEF data cleaning rules. Type 'help' in the console to list all the available commands as below:

```
:> help
 |Nadeef console usage:
 |----------------------------------
 |help : Print out this help information.
 |
 |load <input CleanPlan file> :
 |    load a NADEEF clean plan.
 |
 |detect [rule id] :
 |    start the violation detection with a given rule id number.
 |
 |list :
 |    list available rules.
 |
 |repair [rule id] :
 |    repair the data source with a given rule id number.
 |
 |run [rule id]:
 |    run both detect and clean with a given rule id number.
 |
 |schema [table name]:
 |    list the table schema from the data source.
 |
 |fd [table name] [fd rule value]:
 |    create FD rule with specified table name on the source data.
 |
 |exit :
 |    exit the console.

:>
```

### What is CleanPlan?

NADEEF is driven by CleanPlan. CleanPlan is a JSON file which contains information of which data to be cleaned and which rule to be used.

A sample of CleanPlan is described as below

```json
{
    "source" : {
        "url" : "localhost/unittest",
        "username" : "tester",
        "password" : "tester",
        "type" : "postgres"
    },
    "rule" : [
        {
            "type" : "fd",
            "table" : ["location"],
            "target" : ["location_copy"],
            "value" : ["zip|city, state"]
        }
    ]
}
```
In this CleanPlan there are the following two attributes 

* source: Where is the data to be cleaned.
+ type: the type of the source, it could be a database(Postgres SQL) or a CSV file(csv).
+ url: the url of the database
+ username: the user name of the database
+ password: the password of the user name
* rule: Which rule is going to be used.
+ type: the type of the rule. It can be an user defined rule (UDR) or abstract rule, e.g. (FD, CFD).

### Load, Detect, Repair, and Run

A typical user scenario of NADEEF is to first load the +CleanPlan+ and then runn the rule. In the following text we will through this scenario to introduce some of the most frequent commands in NADEEF.

First we load a CleanPlan called 'sample.json'.

```
:> load sample.json
:INFO:CSVDumper : Successfully created table csv_bank1
:INFO:CSVDumper : Dumped 2 rows in 276 ms.
:INFO:CSVDumper : Successfully created table csv_tran1
:INFO:CSVDumper : Dumped 4 rows in 201 ms.
1 rules loaded in 605 ms.
:>
```

Once it is loaded user can start to use +detect+, +repair+, and +run+ (which is the combination of +detect+ and +repair+) commands. 
For each command there will be a summary printed as below.

```
:> detect
:> [DETECT][==================================================]100 %
Detection summary:
Rule :Rule1563440042
----------------------------------------------------------------
HScope time                                       0 ms
VScope time                                       0 ms
Blocks                                            0
Original tuple count                              0
Iterator time                                     8 ms
DB load time                                      1 ms
Detect time                                      59 ms
Detect call time                                  0 ms
Detect thread count                               1
Detect tuple count                                8
Violation                                         1
Violation export time                            37
----------------------------------------------------------------
Detection finished in 59 ms and found 1 violations.

:>
:> repair
:> [REPAIR][==================================================]100 %
Repair summary:
Repair time                                      10 ms
Rule : Rule1563440042
----------------------------------------------------------------
Repair perCall time                               1 ms
EQ time                                          44 ms
Cell updated                                      1
----------------------------------------------------------------
Repair finished in 10 ms with 1 cells changed.

```

### Violation and Audit table

After each 'detect' iteration all the violation data are stored in the 'violation' table in the database which is specified in the +nadeef.conf+. After each 'repair' all the candidate fixes are stored in the 'repair' table and final update information is stored in the 'audit' table.

An example of violations could be like
```
 vid |      rid       |    tablename     | tupleid | attribute |    value    
-----+----------------+------------------+---------+-----------+-------------
   0 | Rule1949358975 | csv_hospital_10k |    7663 | zipcode   | 90028
   0 | Rule1949358975 | csv_hospital_10k |    7421 | zipcode   | 90028
   0 | Rule1949358975 | csv_hospital_10k |    7421 | city      | LOS ANGELES
   0 | Rule1949358975 | csv_hospital_10k |    7663 | city      | HOLLYWOOD
   1 | Rule1949358975 | csv_hospital_10k |    7663 | zipcode   | 90028
   1 | Rule1949358975 | csv_hospital_10k |    7422 | zipcode   | 90028
   1 | Rule1949358975 | csv_hospital_10k |    7422 | city      | LOS ANGELES
   1 | Rule1949358975 | csv_hospital_10k |    7663 | city      | HOLLYWOOD
```

Here the violations are clustered by 'vid' and each row represents a potential violated cell.

The +repair+ table lists the candidate fixes. It is stored as an equation statement, so (cell 1 = cell 2). An example can be as below:
```
 id  | vid | c1_tupleid | c1_tablename | c1_attribute |  c1_value   | op | c2_tupleid | c2_tablename | c2_attribute |  c2_value   
-----+-----+------------+--------------+--------------+-------------+----+------------+--------------+--------------+-------------
   0 |   0 |       7663 | csv_hospital | state        | CA          |  0 |       7421 | csv_hospital | state        | CA
   0 |   0 |       7421 | csv_hospital | city         | LOS ANGELES |  0 |       7663 | csv_hospital | city         | HOLLYWOOD
   1 |   1 |       7663 | csv_hospital | state        | CA          |  0 |       7422 | csv_hospital | state        | CA
   1 |   1 |       7663 | csv_hospital | city         | HOLLYWOOD   |  0 |       7422 | csv_hospital | city         | LOS ANGELES
   2 |   2 |       7423 | csv_hospital | state        | CA          |  0 |       7663 | csv_hospital | state        | CA
   2 |   2 |       7423 | csv_hospital | city         | LOS ANGELES |  0 |       7663 | csv_hospital | city         | HOLLYWOOD
   3 |   3 |       7663 | csv_hospital | city         | HOLLYWOOD   |  0 |       7424 | csv_hospital | city         | LOS ANGELES
```

The audit table shows which cell and what data has been changed. An example can be like
```
 id | vid | tupleid |  tablename   | attribute |   oldvalue    |  newvalue   |            time            
----+-----+---------+--------------+-----------+---------------+-------------+----------------------------
  1 | 603 |    7424 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  2 | 618 |    7439 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  3 | 600 |    7421 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  4 | 612 |    7433 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  5 | 611 |    7432 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  6 | 619 |    7440 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
  7 | 609 |    7430 | csv_hospital | city      | 'LOS ANGELES' | 'HOLLYWOOD' | 2013-06-13 16:53:44.277998
```