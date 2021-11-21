Welcome to the Test_DevOpsTraining wiki!

**# LINUX:**

Shell : Command line interpreter for Linux, this translates the commands entered by user and converts them into a language understood by Kernel/ Linux OS

* Several users can use a linux computer at the same time, hence it is called as Multi user system
* A user can run multiple programs at the same time, so Linux is a multi-tasking environment

**## Linux Architecture:**
![](https://github.com/BinduDeva/Test_DevOpsTraining/blob/4696308ecec99d079b55ea977797ecf8a53061bf/Linux%20Architecture.png)

**## File System**
![](https://github.com/BinduDeva/Test_DevOpsTraining/blob/4696308ecec99d079b55ea977797ecf8a53061bf/File%20System.png)

**## Commands**:
* _**ls**_ {folder name}
Ex: ls /bin
* _**man**_ {command}
man is nothing but manual, when we want to know more about any command we can use this. 
EX: man ls // this gives all the info about the command 'ls'
type Q to come out of the man page
* _**Clear**_
to clear the commands on the page
* _**history**_
it gives the list of unread commands you have executed. Though the session is terminated and reconnected, this command provides the history of all the commands the user has executed.
* _**.bash_history**_
All the history will be stored under this.
* _**who**_
This will give the list of users that are currently logged in to the system.
* _**whoami**_
This command will give the current user you have logged in to. Like if I have logged in using my userid, 'whoami' gives my username.Since these are multi-user systems this command it wll be useful to check the current logged in user
* _**touch {file name}**_
this will create the file through cmd
* _**ls**_
to get the list of files in the current folder
There are many options in the 'ls' commands
1. _**ls -a**_
This will give the list of dot files Ex: '.profile','.bashrc','.bash_history'.
file name starting with a '.' will be by default a hidden file and it will not be displayed with simple 'ls' command
the space between ls and -a denotes the option, the space denotes the option and the option which we will be giving is -a.
2. _**ls -l**_
-l denotes long list. 'ls -l' gives the long list of details of the fileswhich will have 7 parameters like file name, last updated time, its permissions etc.
3. _**ls -la**_
this will give a long list of all the files along with the hidden files.
4. _**echo "{text to be inserted into the file}" > {file name}**_
this will insert the text in the command to the file.
5. _**ls -t**_
't' will give the recently updated files first.
'ls -t' gives the list of all the files available in the folder sorted in the recently updated files first.
'ls -lat' gives the list of all the files(including hidden files) available in the folder sorted in the recently updated files first. nothing but ascending order
6. _**ls -latr**_
this will be the same as 'ls -lat' but the files will be in descending order of updates. i.e., the files which are recently updated will be last.
7. _**ls -1**_
usually ls will give all the file names in single line, 'ls -1' gives each file in a single line.
Ex1: ls
Output: a b c
Ex2: ls -1
Output:a
b
c
8. _**ls -R**_
R denotes recursive, it will give list of all the files/folders in the current folder and the list of files in the sub directories as well.
Ex: current directory has files/ folders a,b,c and c is a folder which contains x, y files. 
Input: 'ls -R'
Output:
.:
a b c

./c:
x y
 
* _**pwd**_
this will give the present working directory
* _**cd {directory name}**_
change directory
1.  _**to autofill the directory name type the first letter and press 'tab' then it will auto-fill the directory name**_
2. _**'cd ..' will take you back to the previous directory which is one folder back**_(one branch up. Ex: if current directory is sample which is present inside home with the path home/sample, then 'cd..' will take you to home directory)
3. _**if you give only 'cd' without mentioning a directory name, it will by default take you to home directory**_
4. _**cd -**_
This command will take you to the previously worked directory.
5. _**cd ../..**_
This will take you to 2 folders back
6. _**cd .**_
this will give you the present directory similar to 'pwd'. the dot(.) means present working directory in all the commands.

* _**mkdir**_
creates folder

