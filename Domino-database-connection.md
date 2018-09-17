The process to create IBM Domino database connection is very similar to other Database connections. 

![Image](https://raw.githubusercontent.com/nadment/pdi-domino-plugin/master/doc/pdi-domino-database-connection.png)

IBM Domino database connection can be created in two mode:

* __Local client installed__ for local database (leave host name empty) or remote server database. 
* __DIIOP__ minimizes the footprint on the client, but this is a slows down processing.  This option is necessary if you are working in 64bit client environments. 


Server can be local (leave as “”), or enter the server name