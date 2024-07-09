**DISCLAIMER:** This may contain errors, use at own risk. You have been warned

This page describes the steps to put tomcat10 onto NDEx server

# Step 1 - Download Tomcat

Run the commands below on server as user `ndex`, but update the version by looking for latest stable version at:

https://tomcat.apache.org/download-10.cgi

```Bash
# as user ndex
cd /opt/ndex
wget https://dlcdn.apache.org/tomcat/tomcat-10/v10.1.25/bin/apache-tomcat-10.1.25.tar.gz
```

# Step 2 Verify downloaded file

Verify the downloaded file against sha512 by running this command 
(adjust file name based on what is downloaded)

```Bash
shasum -a 512 apache-tomcat-10.1.25.tar.gz
```
Compare above with (adjust filename to match):

https://downloads.apache.org/tomcat/tomcat-10/v10.1.25/bin/apache-tomcat-10.1.25.tar.gz.sha512


# Step 3 Create symlink

Still as user `ndex` create the following symlink (if updating live system this can be delayed, but anywhere `/opt/ndex/tomcat` is mentioned just go to `/opt/ndex/apache-tomcat-10.1.25` or whatever version downloaded)

```bash
cd /opt/ndex
ln -s apache-tomcat-10.1.25 tomcat
```
