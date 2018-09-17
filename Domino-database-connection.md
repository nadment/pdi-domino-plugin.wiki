The process to create IBM Domino database connection is very similar to other Database connections. 

![Image](https://raw.githubusercontent.com/nadment/pdi-domino-plugin/master/doc/pdi-domino-database-connection.png)

IBM Domino database connection can work in two mode:

* __Local__ if IBM Notes client is installed. This mode can access local database or remote server database. To use local connection, the PDI computer must contain __Notes.jar__ in the classpath. 
* __Remote__ for remote server database only (DIIOP). Minimizes the footprint on the client, but this is a slows down processing.  This option is necessary if you are working in 64bit client environments. To use remote connection, the PDI computer must contain __NCSO.jar__ in the classpath. 

The connection specifies the host name or IP addres of the Lotus Domino server (leave host name empty for local) and user credentials that will be used to log in. 

Typically, the port numbers is 63148 for DIIOP

The user's name should be in the format that can be found in the Person document in the __Domino Directory__. 