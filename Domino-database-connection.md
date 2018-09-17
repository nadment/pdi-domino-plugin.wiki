The process to create IBM Domino database connection is very similar to other Database connections. 

The connection specifies the host name or IP address of the Lotus Domino server and user credentials that will be used to log in. 

The database can be specified by its file name (typically a *.nsf file).

The user's name should be in the format that can be found in the Person document in the __Domino Directory__. 

![Image](https://raw.githubusercontent.com/nadment/pdi-domino-plugin/master/doc/pdi-domino-database-connection.png)

In order to connect to a Domino Server or a Lotus Notes system, 2 types of session are possible.

#### Local session

Local session can access local database (leave host name empty) or remote server database. 

A IBM Notes client must be installed locally and the classpath must include __Notes.jar__.

#### Remote session (DIIOP)

Remote session can access remote server database only. 

Minimizes the footprint on the client, but this is a slows down processing.
  
This option is necessary if you are working in 64bit client environments. 

To use remote session, the classpath must include __NCSO.jar__. 

The Domino IIOP (DIIOP) task on the server must be running for remote calls. 

DIIOP uses a the Internet password of the user for authentication. 

Typically, the default port number is 63148 for Domino IIOP.
