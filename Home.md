### Steps to install Keycloak standalone server

####  Setup Keycloak Standalone Server setup
Dcumentation for setting up keycloak server

Download keycloak
Download and unzip keycloak

Here we are installing postgres as a database with keycloak you can use any database supported by keycloak

Keycloak Database Setup

Install Postgres

Within the …​/modules/ directory of your Keycloak distribution, you need to create a directory structure to hold your module definition. The convention is use the Java package name of the JDBC driver for the name of the directory structure. For PostgreSQL, create the directory org/postgresql/main. Copy your database driver JAR into this directory and create an empty module.xml file within it too.

#### Module Directory

db module

After you have done this, open up the module.xml file and create the following XML:

Module XML

<?xml version="1.0" ?>
<module xmlns="urn:jboss:module:1.3" name="org.postgresql">

    <resources>
        <resource-root path="postgresql-9.4.1212.jar"/>
    </resources>

    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
The module name should match the directory structure of your module. So, org/postgresql maps to org.postgresql. The resource-root path attribute should specify the JAR filename of the driver. The rest are just the normal dependencies that any JDBC driver JAR would have.

Create a service to start keycloak

sudo cat > /etc/systemd/system/keycloak.service <<EOF

[Unit]
Description=Jboss Application Server
After=network.target

[Service]
Type=idle
User=root
Group=root
ExecStart=/opt/keycloak-6.0.1/bin/standalone.sh -b 0.0.0.0
TimeoutStartSec=600
TimeoutStopSec=600

[Install]
WantedBy=multi-user.target
Enable SSL for Keycloak server

To enable SSL we need a certificate which here in example we will use Lets encrypt

Follow the steps in this link to create a certificate for your domain

https://certbot.eff.org/lets-encrypt/

We will create a keystore in which we will store certificate chain and private key and give them an alias

openssl pkcs12 -export -inkey{{private key pem path}} -in {{certificate pem path}} -password pass:{{keystore password}} -out {{output keystore name}} -name {{alias}}
Configure standalone xml

Go to {{keycloak folder}}/standalone/configuration
Open Standalone.xml and make following changes
#### Add a driver for postgres(Or your database)

<driver  name="postgresql"  module="org.postgresql">
<xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
</driver>
#### Change the datasource properties

<datasource  jndi-name="java:jboss/datasources/KeycloakDS"  pool-name="KeycloakDS"  enabled="true"  use-java-context="true">
<connection-url>jdbc:postgresql://<Host>:<Port>/{{database_name}}</connection-url>
<driver>{{}drivername}</driver>
<pool>
<max-pool-size>pool size</max-pool-size>
</pool>
<security>
<user-name>database username</user-name>
<password>database password</password>
</security>
</datasource>

#### Register the datasource

While registering change the schema name if you want.

<spi  name="connectionsJpa">
<provider  name="default"  enabled="true">
<properties>
<property  name="dataSource"  value="java:jboss/datasources/KeycloakDS"/>
<property  name="initializeEmpty"  value="true"/>
<property  name="migrationStrategy"  value="update"/>
<property  name="migrationExport"  value="${jboss.home.dir}/keycloak-database-update.sql"/>
<property  name="schema"  value="public"/>
</properties>
</provider>
#### Change network configuration

Inet address for both public and management profile to access it remotely
<interfaces>
<interface  name="management">
<inet-address value="0.0.0.0"/>
</interface>

<interface  name="public">
<inet-address value="0.0.0.0"/>
</interface>
</interfaces>
Default ports from 8080 -> 80 and 8443 -> 443 to not give ports at time of accessing Keycloak
<socket-binding  name="http"  port="${jboss.http.port:80}"/>

<socket-binding  name="https"  port="${jboss.https.port:443}"/>
#### Adding a SSL certificate to Keycloak

Here we will give the keystore we created to keycloak

<ssl>
<keystore  path="your key store pass relative to the next property"  relative-to="jboss.server.config.dir"  keystore-password="yourpassword"  alias="your alias"/>
</ssl>
Configure Keycloak

Create a new Realm.(Eg Mosip)
Create clients for every module.(IDA,Pre-Registration,Registration-processor,Registration-Client,Auth,Resident,Mosip-Client)
Enable Service Account for every Client. These clients will be used by all modules to get secret.

 systemctl start keycloak