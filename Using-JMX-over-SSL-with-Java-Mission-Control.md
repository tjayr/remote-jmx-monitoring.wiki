
## Introduction

Remote JMX has always been a little awkward, most tutorials on the subject tend to avoid any discussion of securing the connection as it makes it _even more awkward_.


## 1. Enable JMX Authentication for the application

To enable authentication for JMX, 2 files need to be created on the server running the application

The password file contains username and password pairs:

jmxremote.password

```
jmc_user   <password>
```

The access file contains roles for each user:

jmxremote.access

```
jmc_user    readwrite \
                create javax.management.monitor.*,javax.management.timer.* \
                unregister
```

Both of these files need to be readable only by the user running Java:

$ chmod 400 jmxremote.password
$ chmod 400 jmxremote.access

Add the following arguments JVM argumnets to activate the authentication:

```
-Dcom.sun.management.jmxremote.authenticate=true
-Dcom.sun.management.jmxremote.access.file=/path/to/jmxremote.access
-Dcom.sun.management.jmxremote.password.file=/path/to/jmxremote.password
```

## 2. Enable SSL

This is where things get a bit trickier.

What needs to happen is key exchange, we need to get the server application to trust the client (java mission contorl) and vice versa.
The keypairs and certificates can be created with Java' keytool, but to easier visualise the process, I'll use Keystore Explorer to create them.
We'll using self signed certificates for this.


### Create keystore for Java Mission Control
### Create a truststore for Java Mission Control

### Create a keystore for the application to be monitored
### Create a truststore for the application to be monitored.

# Create a new public/private keypair in the for Java Mission Control keystore
# Generate a certificate from the keypair in the mission control keystore
# Add the certificate to the application truststore

# Create a new public/private keypair in the for Java Mission Control keystore
# Export a certificate from the keypair in the mission control keystore (jmc-certificate.crt)

# Create a new public/private keypair in the server application keystore
# Export a certificate from the keypair in the server application keystore (server-app.crt)

# Import the `server-app.crt` into the Java mission control truststore (jmc-truststore)
# Import the `jmc-certificate.crt` into the server applications truststore (server-app-truststore)


## 3. Configure Java Mission Control to use