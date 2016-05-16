## **Core Batch Config**

This section defines the core batch properties.

    -"batchName": "H3_Test_01"

BatchName defines a unique name for your distributed copy batch, a 64bit hash id is generated using murmur3 hash from this batch name which is used internally to represent this batch. It is recommended to use different batch names for different file sets.

    -"numWorkers": 10,

NumWorkders defines the number of map workers that will be launched, the input file set is distributed evenly to all the workers to maximize the total transfer size per mapper.

    -"ignoreException": true,

This property specifies if the transfer job should continue if there are any failures in individual file transfers.

    -"statusPath": "/tmp/mdcp",

This property specifies the base path were all batch state, config and reports will be written to. This will be the hdfs location on the cluster where the transfer job is being run.

    -"stateManagerType": "HDFS",

This property specifies the Statemanager type to be used in this batch transfer, it can be either HDFS or DB, If DB is chosen as the statemanager then the db configuration has to be defined, this is described in the sections below,

## **Source Config**

This section defines the Source configuration,

    "path": "/tmp/raj",
    "includeListFile": "/home/soundararajan.velu/includes.list",
    "excludeListFile": "/home/soundararajan.velu/excludes.list",
    "includeRegEx": "",
    "excludeRegEx": "",
    "startTS": 0,
    "endTS": 0,
    "minFilesize": 0,
    "maxFilesize": -1,
    "deleteSource": false,
    "ignoreEmptyFiles": false,
    "transformSource": false,
    "compressionThreshold": 0,
    "customSourceImplClass": "",
    "connectionConfig": 

## **Sink Config**

This Section defines the Sink or Destination configuration,

    "path": "/tmp/raja",
    "compressionCodec": "snappy",
    "useCompression": false,
    "overwriteFiles": true,
    "append": false,
    "customSinkImplClass": "",
    "connectionConfig": 

## **Connection Config**

This section defines the Connection configuration for source and sink.

    "type": "WEBHDFS",
    "securityType": "SIMPLE",
    "host": "test2.flipkart.com",
    "port": 50070,
    "connectionParams": "",
    "userName": "test-user",
    "userPassword": "test-user",
    "keyFile": ""

## **DB State Manager Config**

This section defines the Database State Manager configuration, if DB was used as the State Manger for t he batch.

    "dbConnectionURL": "jdbc:mysql://testdb.flipkart.com:3306/dcm?autoReconnect=true",
    "dbDriver": "com.mysql.jdbc.Driver",
    "dbUserName": "dcm",
    "dbUserPassword": "dcm",
    "dbDialect": "org.hibernate.dialect.MySQL5Dialect"