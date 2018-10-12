Due every version include updates and enhancements, the installation can be always a little other.

# Installation v0.2_alpha
Download the [release](https://github.com/petrk94/ownhealthrecord/releases/download/v0.2-alpha/ownhealthrecord_v0.2_ALPHA.zip) (with wget or another download tool) and extract the zip file in a ready to use folder. The Zip file doesnt contain a root folder, if you extract it your ready to use folder will be the root folder of the installation.

After extracting you have to download etc. the database.sql file and import it via phpmyadmin in your own mysql database. 

This file contains the structure data for the tables, no demo content etc.

Go back to you bash/putty terminal and go in the folder includes. There is the file psl-config.php, you have to set here you database credentials, so you can connect with the database.
After this was made, you can open your subdomain/domain (it should not care about where its located). 

You will see the index.php login file. The login will not work, you have to create an account before, so click on register and you get forwarded to register.php where you type in your credentials (attention, you will not get anything sent by mail, no password recovery; if you forget your password, you have to create a new account to access your data). After getting the successful message, you can go back and login.