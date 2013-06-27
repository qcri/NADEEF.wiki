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