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
./esdoc/exec.sh stack-bootstrap
```

### Step 2 - install
Execute the installer in order to all source code and virtual environments used by the stack:  
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh stack-install
```

## Updating
Once installed you can update the stack as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh stack-update
```

## Uninstalling
Once installed you can uninstall the stack as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh stack-uninstall
```

## Executing shell commands
Once installed you can execute a supported shell command as follows:
```
cd YOUR_WORKING_DIRECTORY  
./esdoc/exec.sh COMMAND_NAME COMMAND_ARG
```
**Note** - most commands will not require an argument.

## Supported commands

general commands
--------
  * install  
    * installs es-doc software (client & server)  
    * sets up required python virtual environments
    * downloads es-doc source code form git-hub
    * initializes es-doc databases

api commands
--------
  * api-test  
    * executes api automated tests  
  * api-run  
    * launches api web application  
  * api-db-init  
    * initializes database  
  * api-db-ingest  
    * ingests published documents from atom feeds  
  * api-db-ingest-debug  
    * runs ingestion debug script  
  * api-comparator-setup  
    * executes comparator setup  
  * api-visualizer-setup  
    * executes visualizer setup  
  * api-misc  
    * executes miscellaneous script  
	
meta-progamming (mp) commands
--------
  * mp-test  
    * executes mp automated tests  
  * mp-build  
    * builds pyesdoc from meta-programming framework  
  * mp-custom-schema  
    * builds custom schema as proof of concept  
	
pyesdoc commands
--------
  * pyesdoc-test  
    * executes pyesdoc automated tests  
  * pyesdoc-publishing-scenario  
    * illustrates pyesdoc usage scenarios    