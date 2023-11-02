Intention is to provide basic guidance to become a MySQL DBA, MySQL database reliability Engineer. This needs a basic understanding of computers, internet and operating systems.

# Linux
## User management commands
* useradd
* userdel
* usermod
* groupadd
* groupdel
* groupmod
* passwd
* chpasswd
* sudo

## File system commands
* pwd   - present working directory
* mkdir - create a directory
* cd    - change directory(go inside a directory)
* ls    - list contents of a directory
* rmdir - remove an empty directory
* rm    - remove a directory or a file
* touch - create a file
* cp    - copy a file or directory
* mv    - rename or move a file or directory
* find  - Search for files and directories within a specified path based on various criteria
* chmod - change file/directory permissions
* chown - change group/ownership of a file/directory
* df    - displays disk space usage of partitions mounted(drives in windows terminology)
* du    - displays disk usage of file or directories
* ln    - create hard or symbolic link(in short soft link/simlink)
* file  - tells file is text, binary, or of a specific format

## Text processing commands
* vi/vim
* cat
* head
* tail
* less/more
* grep
* sort
* uniq
* wc
* tr
* cut
* paste
* join
* sed
* awk

## Process commands
* ps
* kill

## Other commands
* general commands
    * echo
    * clear
    * history
    * alias
* Package manager
    * yum
    * apt
* network commands
    * ifconfig
    * ping
    * netstat
    * telnet
* remote login and remote copy
    * ssh
    * scp
    * rsync
* system information and monitoring
    * hostname
    * free 
    * top
    * vmstat
    * iostat
    * sar
* Compression and archive
    * gzip
    * gunzip
    * tar
* System admin 
    * systemctl
    * cron

# MySQL
## Install MySQL
1. CentOS/RHEL
   * install using package manager
     1. download and install yum repository for mysql8.0
        ```
         search in google download mysql yum repository
         get the dowload url
         wget www.oracle.com/mysql8.rpm
     2. install mysql8.0
        ```
        sudo yum install mysql-server
     3. stop/start/status mysql
        ```
        sudo systemctl status mysql
        sudo systemctl stop mysql
        sudo systemctl start mysql

   * install using binaries
2. Ubuntu
   * install using package manager
   * install using binaries

## SQL
* create database
* create table
* insert rows
* update rows
* delete rows
* select queries
* drop table
* drop database

## Backup and restore
* logical backup - backup is in the form of sql statements
* binary backup - backup is in the form of db files
* online backup - taken when the db server is online and serving
* offline backup - taken when the db server is offline
* full backup - Complete data is backed up
* incremental backups - only changes are backed up

