_## **Installing an application**_

Similar to installing applications in windows, applications can be installed in linux/ unix machines. there will already packages available in Linux/ unix machines, we need to install those packages using the existing package manager.

- _**to install an application either you need to be present in root directory or you can add 'sudo' as prefix to the command.**_

* _**apt-get install tree**_
1. _**apt-get**_ - package manager to be used when installing/updating any package (for ubuntu apt-get is the package manager and it may vary for other flavours of linux/ unix)
2. _**install**_ - to install
3. _**update**_ - to update
4. _**tree**_ - if you want to see it in tree manner
5. _**uninstall**_ - to uninstall an application
6. _**sudo**_ - when permission is denied while executing a command to install any application, prefix 'sudo' to it.
  Ex: sudo apt-get install tree

* _**chocolatey**_ is windows package manager

_**Always execute 'apt-get update' before installing a package**_

_**Command to Identify what kind of type of machine it is, use 'uname -a'**_

Other way to identify the type of machine, type 
* 'yum' if it is working then it is CentOS
* 'apt' if it is working then it is ubuntu 

_**COMMANDS**_:
* _**hostname**_ - gives the name of my machine
* _**logname**_ - whoami and logname are similar, both will give the login user name
* _**basename "$PWD"**_ - present working folder name
* _**cat {filename}**_ - this will give the whole file contents in the command prompt
you can give multiple filenames with the 'cat' command differentiating the files with a space like 'cat abc1 abc2' where abc1 and abc2 are 2 different files.
The response also will be in the order of the file names
* _**cp**_ - copies files
Syntax for file copy : cp source dest
Syntax for directory copy cp -r source dest
* _**rm [options] {filename}**_ - deletes the file
 -r denotes recursive
 -f denotes forcefully, you cannot recover the file if it is forcefully deleted.
 -i prompts you a question before deleting
 -v means verbose, it will display the name of each file that is deleted.
* _**touch**_ - to create empty files
you can create multiples files as well with single execution of touch command
* _**echo**_ - to display something

_**TASK-**_ _**Know more about when to use single and double quotations.**_


_**REDIRECTION OPERATORS**_:

* _**>**_ - Output redirection
* _**<**_ - input redirection
* _**2>**_ - error redirection
* _**>>**_ - append redirection

* ls -l / > test.txt
This command will first check if the file 'test.txt' is existing in the current directory, if it is existing then it will copy the list of all the files with long information(nothing but storing the output of the command ls -l) into the test.txt file. if the file is not available then it will create the file and then will copy the content to it.

_**?? QUERY??**_ Does this override the existing file content or will it append the content? 
_**ANS:**_ this '>' is output redirector and it will copy the command out and will override the file contents(if the file exists) with the current command output .

There will be a variable in Linux that will store the command execution status called '_**Exit Status**_'. This command will store every command status.
* _**0**_ - Successsful
* _**other than 0**_ - failure 
_**Syntax to check exit status variable: echo $?**_








