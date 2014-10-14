## Introduction
The esdoc-shell is the command line interface between a system admin / developer / user and the ES-DOC software stack.  The shell consists of a primary script file: **exec.sh** and uses 2 config files which are installed along with the stack.

## Installing
**Step 1: Download source code from GitHub**
```
cd YOUR_WORKING_DIRECTORY
git clone https://github.com/ES-DOC/esdoc-shell.git esdoc
```

**Step 2: Run bootstrapper**
```
cd YOUR_WORKING_DIRECTORY
./esdoc/exec.sh stack-bootstrap
```
This will create config files in the following sub-folder: **./esdoc/ops/config**.  Edit these file to reflect the setup of your environment.

**Step 3: Run installer**
```
cd YOUR_WORKING_DIRECTORY
./esdoc/exec.sh stack-install
```
This downloads the full ES-DOC stack source code and creates a local python executable plus the associated virtual environments required to run various aspects of the stack.

**Step 4: Create aliases**
To setup ES-DOC command line aliases add the following line to your bash profile file ($HOME/.bash_profile):
```
test -f YOUR_WORKING_DIRECTORY/esdoc/exec.aliases && source YOUR_WORKING_DIRECTORY/esdoc/exec.aliases
```  
Remember to start a new bash session if you wish to use these aliases immediately.

**Step 5: Verify**  
To verify that the install went OK simply open a new command line session and type: **esdoc-help**.  You should see help information regarding the full set of supported ES-DOC shell commands.  

## Updating
```
cd YOUR_WORKING_DIRECTORY
./esdoc/exec.sh stack-update
```
Please update whenever you receive notification of an ES-DOC release.

## Uninstalling
```
cd YOUR_WORKING_DIRECTORY
./esdoc/exec.sh stack-uninstall
```
## Executing commands  
To see the list of commands upported by the shell simply open a new command lines session and type esdoc-help.  Each of the supported commands along with their expected parameters are listed.
