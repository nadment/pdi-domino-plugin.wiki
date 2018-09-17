The process to create IBM Domino database connection is very similar to other Database connections. 

![Image](https://raw.githubusercontent.com/nadment/pdi-domino-plugin/master/doc/pdi-domino-database-connection.png)

IBM Domino database connection can be created in two mode:

* __Local client installed__ [Notes.jar] for local database  or remote server database. 
* __DIIOP__ [NCSO.jar] for remote server database only. Minimizes the footprint on the client, but this is a slows down processing.  This option is necessary if you are working in 64bit client environments. 

The connection specifies the host name or IP addres of the Lotus Domino server (leave host name empty for local) and user credentials that will be used to log in. 

Typically, the port numbers is 63148 for DIIOP

The user's name should be in the format that can be found in the Person document in the __Domino Directory__. 