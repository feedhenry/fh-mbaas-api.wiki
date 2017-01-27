# Sync Framework (fh.sync)

## Sync Pages

* [Sync Protocol](Sync Protocol) <-- TODO: port from google doc
* [Sync Server API](Sync Server API) <-- TODO: port from CP, use as upstream
* [Sync Client API](Sync Client API) <-- TODO: port from CP, use as upstream

## Sync Terminology

### Sync Protocol

The protocol used between the [Sync Client](#sync-client) and [Sync Server](#sync-server).
See [Sync Protocol](Sync Protocol) for more details.

### Sync Server

The Sync Server is a Node.js implemention of the server part of the [Sync Protocol](#sync-protocol).
It is included in the fh-mbaas-api module. It:
* exposes the [Sync Server API](Sync Server API) for integrating with a [DataSet Backend](#dataset-backend)
* runs the [Sync Server Loop](#sync-server-loop), updating [DataSets](#dataset) when updates from a [DataSet Backend](#dataset-backend) are detected

### Sync Client

The Sync Client is an implementation of the client part of the [Sync Protocol](#sync-protocol)
There are 3 Sync Client implementations available:
* Javascript, in the [FeedHenry Javascript SDK](https://github.com/feedhenry/fh-js-sdk/blob/master/src/modules/sync-cli.js)
* Objective C, in the [FeedHenry iOS SDK](https://github.com/feedhenry/fh-ios-sdk/tree/master/fh-ios-sdk/Sync)
* Java, in the [FeedHenry Android SDK](https://github.com/feedhenry/fh-android-sdk/tree/master/fh-android-sdk/src/main/java/com/feedhenry/sdk/sync)

The Sync Client:
* exposes the [Sync Client API](Sync Client API) to the frontend for CRUDL actions against a [DataSet](#dataset)
* runs the [Sync Client Loop](#sync-client-loop), making a call to the [Sync Server](#sync-server) at the specified [Sync Frequency](#sync-frequency) for a particular [DataSet](#dataset).

### Sync Server Loop

The Sync Server Loop is a function that runs continuously in the [Sync Server](#sync-server) with a 500ms wait between each run.
Each run it iterates over all [DataSet Clients](#dataset-client) to see if a [DataSet](#dataset) should be synced from the [DataSet Backend](#dataset-backend).

### Sync Client Loop

The Sync Client Loop is a function that runs continuously in the [Sync Client](#sync-client) with a 500ms wait between each run.
Each run it iterates over all [DataSet Clients](#dataset-client) to see if a [DataSet](#dataset) should be synced with the [Sync Server](#sync-server).

### Sync Frequency

In the [Sync Client](#sync-client), this is the frequency to check for updates from the [Sync Server](#sync-server) for a particular [DataSet](#dataset).
In the [Sync Server](#sync-server), this is the frequency to check for updates from the [DataSet Backend](#dataset-backend) for a particular [DataSet](#dataset).

*NOTE*: It is possible to configure the frequency differently on the client and server. However, the frequency should be the same to avoid issues where:
* the client is calling more frequently than the server is checking for updates from the [DataSet Backend](#dataset-backend), causing unnecessary traffic from the client
* the client is calling less frequently than the server is checking for updates from the [DataSet Backend](#dataset-backend), causing the server to think that client is no longer active and dropping its [DataSet](#dataset) from the cache

### DataSet

A DataSet is a collection of records being synchronized between 1 or more [Sync Clients](#sync-client), the [Sync Server](#sync-server) and the [DataSet Backend](#dataset-backend).

### DataSet Backend

The system of record for data being syncrhronized between the [Sync Client](#sync-client) and the [Sync Server](#sync-server).
It could be anything that provides an API that can be integrated with from the [Sync Server](#sync-server) e.g. a mysql database, a SOAP service.
The Sync Server exposes the [Sync Server API](Sync Server API) for integrating with a DataSet Backend.

### DataSet Client

A DataSet Client is a configuration stored in the [Sync Client](#sync-client) & [Sync Server](#sync-server) for each [DataSet](#dataset) that is actively syncing between the client & server.
It contains data such as:
* the [Sync Frequency](#sync-frequency) of the [DataSet](#dataset) 
* any query parameters to include when making calls to the [DataSet Backend](#dataset-backend)
* the latest [Hash](#hash) of the [DataSet Records](#dataset-record)
* if a sync with the [DataSet Backend](#dataset-backend) is currently in progress

### DataSet Record

A DataSet Record is an individual record in a [DataSet](#dataset).
It contains:
* the raw data that this record represents e.g. the Row values from a MySQL table
* a [Hash](#hash) of the raw data

### Hash

There are 2 types of Hash used in the Sync Protocol:
* hash of an individual [DataSet Record](#dataset-record)
    * this is used to compare individual records to see if they are different
* hash of all [DataSet Records](#dataset-record) for a particular [DataSet Client](#dataset-client)
    * this is used to compare a clients set of records with the servers without having to iterate over all records

