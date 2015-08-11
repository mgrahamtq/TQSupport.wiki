JMS issue at OTPP.

We will have to generate a new jar file for org.topbraid.jms every time they switch between versions of EVN.
The process to be followed is documented at-
https://github.com/TopQuadrant/TopBraid-Suite/wiki/JMS-in-TopBraid



TopBraid and stuff as a server or a client for JMS systems. In the server mode, we provide a hook to fire a SPARQLMotion script whenever a message is posted to the JMS bus. In the client mode, we can send a message from using the sml:ExportToJMS module to a JMS Bus. We have tested support for the following JMS bus systems -
ActiveMQ: The following jars are needed in the dropins folder order to make Topbraid work in the client mode for ActiveMQ - activemq-client-5.8.0, geronimo-j2ee-management_1.1_spec-1.0.1.
HornetQ: Customer -Computas
TIBCO: Customer -OTPP. For usage in the client mode. We made a new OSGI compliant jar file for the project org.topbraid.jms after adding the TIBCO jars in the lib directory. The following jars were packaged-
jms.jar
tibcrypt.jar
tibemsd_sec.jar
tibjms.jar
tibjmsadmin.jar
tibjmsapps.jar
tibjmsufo.jar
tibrvjms.jar

Process for generating the bundle org.topbraid.jms including the TIBCO jms jars-
Add a folder called lib under the project org.topbraid.jms
Add all of the above jar files in the newly created lib folder.
Open MANIFEST.MF.
In the Overview tab enter the exact version of the file you want. eg. "4.6.0.v20141229-1502R". You can get this version number by looking at apache-tomcat-7.0.55\webapps\evn\WEB-INF\eclipse\plugins\org.topbraid.jms_4.6.0.v20141229-1502R in an exploded version of EVN where you are trying to replace this file. Make sure that this version number matches.
In the runtime tab, Click "Add" under classpath and add all the newly added jar files and save the MANIFEST.MF
Single Click on the project "org.topbraid.jms" and click File -> Export -> Plugin development -> Deployable plug-ins and fragments. Click Next.
Select the radio button "Archive file" and select the location of the zip file to be created.
Click "finish".
Explode the newly created zip file to find the freshly generated jar.

Follow the steps below to make the new EVN work with the jar generated above.
Start with installing a fresh EVN installation - Delete workspace, delete work folder, delete webapps/evn folder.
Configure web.xml
Shutdown tomcat
Startup tomcat
Shutdown tomcat, after a clean startup.
replace \TOMCAT_ROOT\webapps\evn\WEB-INF\eclipse\plugins\org.topbraid.jms_4.6.0.v20141229-1502R with the jar file generated above.
make sure dropins folder is empty.
remove the folder - TOMCAT_HOME\work\Catalina\localhost\evn
startup tomcat
Register EVN
Please delete the work folder under tomcat, wipe out the workspace and restart tomcat whenever testing the behaviour of OSGI compliant jar files in the dropins. Be careful only to include the necessary jar files mentioned above as duplicate classes during runtime can lead to class loading issues which are hard to debug. Tickets for JMS related issues-https://tqdevelopment.atlassian.net/browse/EVN-463http://support.topquadrant.com/scp/tickets.php?id=191
