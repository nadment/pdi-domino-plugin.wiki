The process to create IBM Domino database connection is very similar to other Database connections. 

![Image](https://raw.githubusercontent.com/nadment/pdi-domino-plugin/master/doc/pdi-domino-database-connection.png)

IBM Domino database connections can be created in two mode:

* __Local__: client installed, for local database or remote server database. 
* __DIIOP__: Allows you to bypass the local client and instead execute remote instructions to the server.  Minimizes the footprint on the client, but this is a slows down processing.  This option is necessary if you are working in 64bit client environments. 


Server can be local (leave as “”), or enter the server name