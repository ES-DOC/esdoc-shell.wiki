## Introduction
The esdoc-shell is the primary interface between a system admin / developer / user and the esdoc software stack.  The shell consists of a primary script file: **exec.sh** plus other secondary script files.  It uses 2 config files: **config.json** and **exec.config** which should be edited accordingly.

## Pre-requisites
1. PostGres 9.3 server - this must be installed somewhere in your network with the default db user (postgres) and the default db template (template0).  You must configure the ~/.pgpass and/or ~./pg_hba.conf files upon all install machines so as to grant access permissions to the esdoc db server.

## Installation
Installation of the prodigies software stack is a 2 step process:
### Step 1 - bootstrap
Execute the bootstrap to prepare your system for installation.  After running the bootstrap there will be a single directory called esdoc.
```
cd YOUR_WORKING_DIRECTORY  
git clone https://github.com/ES-DOC/esdoc-shell.git esdoc
./esdoc/exec.sh bootstrap
```

### Step 2 - install
Execute the installer in order to all source code and virtual environments used by the stack:  
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh install
```

## Updating
Once installed you can update the stack as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh update
```

## Uninstalling
Once installed you can uninstall the stack as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh uninstall
```

## Executing shell commands
Once installed you can execute a supported shell command as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh COMMAND_NAME COMMAND_ARG
```
**Note** - most commands will not require an argument.

## Supported commands

### run-api
Launches esdoc-api web application.  **Note** - not yet implemented.  

### run-db-setup
Runs database setup resulting in the creation and initialisation of 2 databases: **esdoc** & **esdoc_test**.  Requires PostGres authentication settings are defined as detailed in the pre-requisites above.

### run-db-backup
Backs up esdoc databases.  **Note** - default backup location is _esdoc/db/backups_.

### run-db-restore
Restores esdoc databases.  **Note** - not yet implemented.

### run-db-uninstall
Uninstalls (i.e. deletes) esdoc databases.  Performs a backup prior to deletion.

### run-db-server-install
Installs postgres 9.3 upon the target CENTOS server.  **Note** - do not run unless absolutely sure.

### run-tests
Executes the set of esdoc automated tests.  This command supports the following arguments so as to run specific tests:
* **all** - executes all tests.  
* **main** - executes main tests.  
* **api-utils-ep** - executes api endpoint related tests.  
* **api-utils-ws** - executes api web-socket tests. 
* **api-sim-metrics** - executes api simulation metrics tests.  
* **cv** - executes controlled vocabulary tests.  
* **db** - executes all database tests.  
* **db-main** - executes main database tests.  
* **db-mq-hooks** - executes database message queue hook related tests.  
* **db-types** - executes database table type tests.  
* **mq** - executes all message queue tests  
* **u-config** - executes tests over all utility functions  
* **u-config** - executes tests over configuration utility functions  
* **u-convert** - executes tests over conversion utility functions    