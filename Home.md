# Sync Framework (fh.sync)

## Sync Pages

* [Sync Protocol](Sync Protocol) <-- TODO: port from google doc
* [Sync Server API](Sync Server API) <-- TODO: port from CP, use as upstream
* [Sync Client API](Sync Client API) <-- TODO: port from CP, use as upstream

## Sync Terminology

### Sync Protocol

The protocol used between the [Sync Client](#Sync_Client) and [Sync Server](#Sync_Server).
See [Sync Protocol](Sync Protocol) for more details.

### Sync Server

The Sync Server is a Node.js implemention of the server part of the [Sync Protocol](#Sync_Protocol).
It is included in the fh-mbaas-api module. It:
* exposes the [Sync Server API](Sync Server API) for integrating with a [DataSet Backend](#DataSet_Backend)
* runs the [Sync Server Loop](#Sync_Server_Loop), updating [DataSets](#Dataset) when updates from a [DataSet Backend](#DataSet_Backend) are detected

### Sync Client

The Sync Client is an implementation of the client part of the [Sync Protocol](#Sync_Protocol)
There are 3 Sync Client implementations available:
* Javascript, in the [FeedHenry Javascript SDK](https://github.com/feedhenry/fh-js-sdk/blob/master/src/modules/sync-cli.js)
* Objective C, in the [FeedHenry iOS SDK](https://github.com/feedhenry/fh-ios-sdk/tree/master/fh-ios-sdk/Sync)
* Java, in the [FeedHenry Android SDK](https://github.com/feedhenry/fh-android-sdk/tree/master/fh-android-sdk/src/main/java/com/feedhenry/sdk/sync)

The Sync Client:
* exposes the [Sync Client API](Sync Client API) to the frontend for CRUDL actions against a [DataSet](#Dataset)
* runs the [Sync Client Loop](#Sync_Client_Loop), making a call to the [Sync Server](#Sync_Server) at the specified [Sync Frequency](#Sync_Frequency) for a particular [DataSet](#Dataset).

### Sync Server Loop

The Sync Server Loop is a function that runs continuously in the [Sync Server](#Sync_Server) with a 500ms wait between each run.
Each run it iterates over all [DataSet Clients](#Dataset_Client) to see if a [DataSet](#Dataset) should be synced from the [DataSet Backend](#DataSet_Backend).

### Sync Client Loop

The Sync Client Loop is a function that runs continuously in the [Sync Client](#Sync_Client) with a 500ms wait between each run.
Each run it iterates over all [DataSet Clients](#Dataset_Client) to see if a [DataSet](#Dataset) should be synced with the [Sync Server](#Sync_Server).

### Sync Frequency

In the [Sync Client](#Sync_Client), this is the frequency to check for updates from the [Sync Server](#Sync_Server) for a particular [DataSet](#Dataset).
In the [Sync Server](#Sync_Server), this is the frequency to check for updates from the [DataSet Backend](#DataSet_Backend) for a particular [DataSet](#Dataset).

*NOTE*: It is possible to configure the frequency differently on the client and server. However, the frequency should be the same to avoid issues where:
* the client is calling more frequently than the server is checking for updates from the [DataSet Backend](#DataSet_Backend), causing unnecessary traffic from the client
* the client is calling less frequently than the server is checking for updates from the [DataSet Backend](#DataSet_Backend), causing the server to think that client is no longer active and dropping its [DataSet](#Dataset) from the cache

### DataSet

A DataSet is a collection of records being synchronized between 1 or more [Sync Clients](#Sync_Client), the [Sync Server](#Sync_Server) and the [DataSet Backend](#DataSet_Backend).

### DataSet Backend

The system of record for data being syncrhronized between the [Sync Client](#Sync_Client) and the [Sync Server](#Sync_Server).
It could be anything that provides an API that can be integrated with from the [Sync Server](#Sync_Server) e.g. a mysql database, a SOAP service.
The Sync Server exposes the [Sync Server API](Sync Server API) for integrating with a DataSet Backend.

### DataSet Client

A DataSet Client is a configuration stored in the [Sync Client](#Sync_Client) & [Sync Server](#Sync_Server) for each [DataSet](#Dataset) that is actively syncing between the client & server.
It contains data such as:
* the [Sync Frequency](#Sync_Frequency) of the [DataSet](#Dataset) 
* any query parameters to include when making calls to the [DataSet Backend](#DataSet_Backend)
* the latest [Hash](#Hash) of the [DataSet Records](#DataSet Record)
* if a sync with the [DataSet Backend](#DataSet_Backend) is currently in progress

### DataSet Record

A DataSet Record is an individual record in a [DataSet](#Dataset).
It contains:
* the raw data that this record represents e.g. the Row values from a MySQL table
* a [Hash](#Hash) of the raw data

### Hash

There are 2 types of Hash used in the Sync Protocol:
* hash of an individual [DataSet Record](#DataSet Record)
    * this is used to compare individual records to see if they are different
* hash of all [DataSet Records](#DataSet Record) for a particular [DataSet Client](#Dataset_Client)
    * this is used to compare a clients set of records with the servers without having to iterate over all records

