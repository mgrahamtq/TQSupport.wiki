

find / -name java -type f 2> /dev/null

/usr/local/java/jre/bin/java
/usr/local/java/jdk1.6.0_31/jre/bin/java
/usr/local/java/jdk1.6.0_31/bin/java
/usr/local/java/bin/java



192.168.10.128

On linux :

export CATALINA_OPTS=-Xms16m -Xmx256m;

-Xms � is the minimum or initial size of your heap
-Xmx � is the maximim size

export JAVA_OPTS=�-Xms128m -Xmx256m�

Try to set PermSizeand MaxPermSize values. and that should be set at tomcat startup in Catalina.sh and then stop and start using this script.

set CATALINA_OPTS=-server -Xmx1024m -Xmx1024m -XX:PermSize=512m -XX:MaxPermSize=512m





-xms is the start memory (at the VM start), -xmx is the maximum memory for the VM

eclipse.ini : the memory for the VM running eclipse
jre setting : the memory for java programs run from eclipse
catalina.sh : the memory for your tomcat server


Kernel tuning

(these depends on your OS)

Edit: /etc/security/limits.conf, add lines:

soft nofile 10240
hard nofile 10240

**************************************************

This problem was resolved by editing the host file (/etc/hosts in the case of my unix box). What had happened in my case was that the box was using the IP address of the external cisco box, when it should have been using its internal IP. So I would recommend looking and checking what your host name resolve to. 


 permsize=1024 and maxpermsize=2048

# System-wide configuration file for tomcat6 services 
# This will be sourced by tomcat6 and any secondary service 
# Values will be overridden by service-specific configuration 
# files in /etc/sysconfig 
# 
# Use this one to change default values for all services 
# Change the service specific ones to affect only one service 
# (see, for instance, /etc/sysconfig/tomcat6) 
# 

# Where your java installation lives 
JAVA_HOME="/etc/alternatives/jre" 

# Where your tomcat installation lives 
CATALINA_BASE="/usr/share/tomcat6" 
CATALINA_HOME="/usr/share/tomcat6" 
JASPER_HOME="/usr/share/tomcat6" 
CATALINA_TMPDIR="/var/cache/tomcat6/temp" 

# You can pass some parameters to java here if you wish to 
#JAVA_OPTS="-Xminf0.1 -Xmaxf0.3" 

# Use JAVA_OPTS to set java.library.path for libtcnative.so 
#JAVA_OPTS="-Djava.library.path=/usr/lib" 
JAVA_OPTS="-Xmx1024000000 " 
export JAVA_OPTS 

# What user should run tomcat 
TOMCAT_USER="tomcat" 

...etc, etc... 

Additionally, I also modified /etc/sysconfig/tomcat6. The entire file is now as follows: 

## Path: Network/WWW/J2EE/Tomcat 
## Type: string 
## Default: "" 
# 
# Must point at your Java Development Kit installation or left empty 
# 
JAVA_HOME="/etc/alternatives/jre/" 

## Path: Network/WWW/J2EE/Tomcat 
## Type: string 
## Default: "" 
# 
# (Optional) Java runtime options used when the "start", 
# "stop", or "run" command is executed. 
# 
JAVA_OPTS="-Xmx1024000000 " 
export JAVA_OPTS 

## Path: Network/WWW/J2EE/Tomcat 
## Type: string 
## Default: "" 
# 
# Additional options that should be appended to the tomcat startup.sh script (e.g. "-security") 
# 
TOMCAT_OPTS="" 

## Path: Network/WWW/J2EE/Tomcat 
## Type: string 
## Default: "" 
# 
# (Optional) Java runtime options used when the "start", 
# "stop", or "run" command is executed. If you need more 
# memory, you could enter something like " -Xmx256M" here, 
# to increase the Java heap size to 256 MB. 
# 
CATALINA_OPTS="" 