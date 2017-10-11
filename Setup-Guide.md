Aurora Setup Guide
==================
This guide explains how to setup Aurora on Ubuntu. For Arch linux, steps are similar. Aurora comprises of 3 parts, each of which can be installed on different machine (Judge and WebUI can also be replicated on many boxes for load balancing), but this guide explains how to do it on single machine. The 3 parts are Database, Judge and Web UI.

### LAMP Setup (Prerequisite)
Aurora's Web UI runs on php and database on MySQL, both are part of lamp stack. So we need to install lamp server. To install lamp server run following command

    sudo apt-get install lamp-server^

During installation you will be prompted to set mysql's root user password.

Installing phpmyadmin will come in handy for database management. (You can also opt for any other such software, such as adminer, but the guide references phpmyadmin in install steps). To install phpmyadmin run 

    sudo apt-get install phpmyadmin

During installation you will be prompted for server type (choose apache2) and mysql's root user password.

### Database Setup
Now we can proceed to installation of Database. It is recommended to create a separate user for aurora.
To create a user, login to [phpmyadmin](http://localhost/phpmyadmin). Go to Users page and click on add new user. Give any username and password. For host you can choose Local if you are installing all components on same machine, otherwise you will need to set host configuration according to locations of Judge and Web UI boxes.

Also select 'Grant all privileges on wildcard name (username\_%)' in 'Database for user' section. This is required as ranking system of Aurora requires some administrative privileges.

Logout and login with newly created user. Open and copy contents of aurora_main.sql file, found in DB folder of Aurora repository. Go to SQL tab in phpmyadmin. Paste and run the commands.

This will create a db named 'aurora_main' and tables inside this database. If you want to give some other name to database then change line #22 and #23 of sql file accordingly. Now database setup is complete.

### Judge Setup
There are scripts to setup judge and compilers, inside a sandbox (chroot jail) for both ubuntu and arch linux, found in Judge folder of the repository. You need to run it as root user. To run the script in ubuntu, simply go to judge folder and run 

    sudo ./ubuntu_setup.sh

Similarly, for Arch Linux run arch_setup.sh.

For Ubuntu users script will ask for 
 1. **Architecture of the system:** Enter 1 for 32 bit system and 2 for 64 bit system.
 2. **Suite name:** This is the version name for ubuntu. It is recommended to use trusty (16.04) as it is an LTS version. But you can enter any other suite name later than Xenial Xerus (16.04).
 3. **Target path:** Full path of location where you want to setup judge. Eg. /home/username/judge
 4. **Mirror URL:** Url for Ubuntu repo. By default it takes 'http://archive.ubuntu.com/ubuntu/' but you can give any other url.
 5. **Judge Script Location:** By default it takes the url of github's repo. But you are free to use link to any other repo, in case you are using a forked version of Aurora.

For Arch Linux user, script will ask for only target path and Judge Script Location.

During installation, you might be prompted several times for confirmation to install some components (like compilers) by system. Confirm them to proceed. At completion you will see following output.
![Judge Install Log](https://1.bp.blogspot.com/-F1LW2tucpgI/VjOeOb1IH6I/AAAAAAAABzo/_na1MaOnODs/s1600/judge.png)
Note that you have to update few variables in the installed judge.py according to your setup. The log also  prints the command which will let you do this. In above case it is 'sudo nano /home/administrator/pushkar/judge/home/judge/judge.py'.

After updating the printed variables, the setup for judge is complete. You can use command ```sudo startjudge``` to start the judge. In case, you encountered some error, you can contact me but make sure you dump all the logs generated during installation in a text file and attach the same in the mail.

### Web UI Setup
Copy files inside Web Interface folder to any folder inside /var/www/ to host it. Or configure apahce to host the directory where Web Interface folder is located.

Aurora's web interface requries url rewirte functionality. If you are shown 404 error for various pages then most probably it is disabled. 
To enable it in ubuntu run

    sudo ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load

in Arch Linux uncomment following line in **httpd.conf**

    LoadModule rewrite_module modules/mod_rewrite.so

You also need to enable following extention for php. In Ubuntu both of them are already enabled. For Arch Linux just uncomment the lines in php.ini.

    extension=openssl.so
    extension=pdo_mysql.so

To set limit of maxmium file size that can be uploaded you need to change following in **php.ini** according to your prefference.

    post_max_size = 20M
    upload_max_filesize = 20M

##### Initial Configuration

After all server configuration and database are in place, it is time to edit config.php
You need to edit following line in config.php

    define("SITE_URL", "http://" . $_SERVER['HTTP_HOST'] . "/aurora");      // path to directory
    define("SQL_USER", "aurora");           // Database username    
    define("SQL_PASS", "aurora");           // Database password
    define("SQL_DB", "aurora_main");        // Database name  
    define("SQL_HOST", "127.0.0.1");        // Database host
    define("SQL_PORT", "3306");             // Database port

First line specifies the path of the directory. Delete ```. "/aurora"``` in case it is the root of web server otherwise update it accordingly. Other options are for MySQL Database settings. 

If you have successfully completed the setup, then you should be able to login using 
UserID    : judge
Password  : aurora

### Connecting Judge and Web UI
By default Aurora is configured to look for judge on 127.0.0.1:8723. If you installed aurora on one system and didn't change host and port configuration in judge.py, then it should automatically connect otherwise you should go to Admin > Judge Settings and update socket settings to point to judge.

### Load Balancing using multiple systems.
Aurora is designed to scale easily to load offered by a school/university on just one system. But in case your load is far more, you can replicate judge and web ui on different systems. For Web UI you can point your domain to multiple boxes where Web UI is installed.

For Judge however, you will need distributer.py present in judge folder. It is simple python script which distributes load to different judges installed. All you need to do is edit line #8 and #47 of distributer.py. Line #8 contains list of tupple of host and port of various judges. And line #47 is the host and port of distributer. Finally, go Admin > Judge Settings on Web UI and update sockets settings to point to distributer.py.