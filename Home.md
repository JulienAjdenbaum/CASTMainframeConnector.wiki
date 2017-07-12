# Mainframe Connector, v0.8.1

## What this extension contains?
- java:
    Creates dependencies to Mainframe Cobol requests using com.ibm.cics.Program, com.ibm.cics.TDQ
    Create unknown queue objects when JEE is calling the Queue and the named Queue has not been analyzed yet.
- .Net:
    Creates dependencies to Database as well as type of queries (CRUD) when using Sql queries. This is when the embedded SQL is using Linq.

## In what situation should you install this extension?
This extensions should be used on .Net applications using Linq and in Java applications using com.ibm.cics.* in order to create the necessary links and objects.  

## Function Point, Quality and Sizing support

This extension provides the following support:
   * Function Points (transactions): a green tick indicates that OMG Function Point counting and Transaction Risk Index are supported
   * Quality and Sizing: a green tick indicates that CAST can measure size and that a minimum set of Quality Rules exist

## CAST AIP compatibility

### This extension is compatible with:
CAST AIP >7.3.x to CAST AIP 8.2

### Supported DBMS servers
All DBMS available for CAST AIP 

## Bug Fix List
* None so far

## Download and installation instructions

Please see:  [Extension Link Installation](http://doc.castsoftware.com/display/DOCEXT/Extension+download+and+installation)