### Initial metadata fields
These are for documentation only.
```{
    "ConfigName":"PP-main",
    "Branch":"PP-main",
    "Version":"0.5.2",
    "Date":"2020-06-09",
```
### Application selection.  Use the short name of the application.
don't put the long ecd://... name on publically visible space.
Could be multiple.
```
    "appStem":["userControl","linear","adaptive"],
```
## Logging.  
Logfile name <app> is replaced with the appStem.
Log level should be one of "ERROR","WARN","INFO","DEBUG" or "TRACE".
```
    "logLevel":"INFO",
    "logname":"EA_<app>0.log",
```
## Rebuilding Nets from tables.
Right now assume that tables are in a Google Sheets document.  The TableID is the unique part of the access URL.
The `netdir` and `tabdir` fields specify the subdirectories containing the nets and tables respectively.
If the `TableID` and `download.sh` script are specified, the tables will be downloaded from the web.  Otherwise, the versions in the PP-EA package are used.
The `NetsName`, `NodesName`, `OmegaName`, `QName` and `StatsName` refer to the name of the tabs containing those tables.
The `profModel` referse to the name of the proficiency model.
The `manifestFile` and `statFile` are outputs of the model building and are placed in the `netdir`.
```
    "rebuildNets":true,
    "Tables":{
        "netdir":"nets",
        "tabdir":"tables",
        "TableIDComment":"This is the unique part of the spreadsheet ID.",
        "TableID":"16LcEuCspZjiBoZ3-Y1R3jxi1COXmh9vuTa9GwH1A_7Q",
        "downloadScript":"download.sh",
        "NetsName":"Nets",
        "NodesName":"Nodes",
	"OmegaName":"Omega",
        "QName":"Q",
        "StatName":"Statistics",
        "profModel":"PP_OrangeNodes_6",
        "manifestFile":"PPManifest.csv",
        "statFile":"StatisticList.csv"
    },
```
## Listeners
### Proc4 interface and message database.
The `sender` is metadata for Proc 4 messages.
The `lscolname` is the name of the database collection for the ListenerSet. 
```
    "sender":"EA_<app>",
    "lscolname":"Messages",
```
Each listener gets its own section of metadata.
```
    "listeners":[
```
### Injection Listener
This adds a new record to a collection each time it catches a message.
`name` -- ID for listener (required).
`type` -- Class name of listener class (see Proc4 documentation).
`sender` -- Value for sender field of message (does <app> substitution).
`dburi` -- Value <dburi> means take from EAini.R value.
`dbname` -- Name of database in which the receiving collection is.
`colname` -- Name of receiving collection.
`messages` -- List of message types to capture.

Example looks for "Statistics" messages and injects them in the "Statistics" collection in the "ASRecords" database.
```
	{
	     "name":"ToAS",
	     "type":"InjectionListener",
	    "sender":"EA_<app>",
	    "dburi":"<dburi>",
	    "dbname":"ASRecords",
	    "colname":"Statistics",
	    "messages":["Statistics"]
	},
```
### UpdateListener
This one updates the current record for the student rather than inject a new record.
`targetField` what field of the target object should be updated.
`jsonEncoder` name of an R function that encodes the data for the target field.

This updates the data field of the Statistics collection in the Proc4 database.  It uses the 'stats2json' function to
summarize the results.
```
	{
	    "name":"PPStats",
	    "type":"UpdateListener",
	    "dburi":"<dburi>",
	    "dbname":"Proc4",
	    "colname":"Statistics",
	    "targetField":"data",
	    "jsonEncoder":"stats2json",
	    "messages":["Statistics"]
	}
	    
    ],
```
# Engine Configuration
`SRreset` -- logical flag, should student records be reset?  (Yes for rescoring, No for continuing server).
`listenerReset` -- Can be "All", "Set" (reset just the set) or name of specific listeners or "None"
`netdir` -- name of directory containing nets.
```
    "SRreset":true,
    "listenerReset":"ALL",
    "netdir":"nets",
```
## Engine construction args.
`manifestFile` -- name of mainfest configuration file
`statFile` -- name of statistics configuration file
`histNodes` -- list of nodes for which we are collecting histories (currently untested feature).
`profModel` -- name of proficiency model.
`waittime` -- time to wait if message queue is empty.
```
    "EAEngine":{
        "manifestFile":"PPManifest.csv",
        "statFile":"StatisticList.csv",
        "histNodes":["Physics"],
        "profModel":"PP_OrangeNodes_6",
        "waittime":0.25
    },
```
# Filters
Filters are run on the database before scoring starts/restarts:
```
    "filter":{
```
## Record Removal
Records matching the query are removed from the database.  This is useful if you want to clean and reload.
```
        "RemoveComment":"Records matching query are removed.",
        "doRemove":false,
        "remove":{},
```
## Import from previous export file.
This is useful for restoring the database from backup.
Import file should be in the top level PP-EA directory.
```
	"importFile":"",
```
## Purge Unneeded Records
This is used to purge records which will not be scored to improve efficiency.
Typically only needed after an import.
```
        "doPurge":false,
        "purge":{},
```
## Clear Processed Flags
If rescoring, want to clear the processed flags.
Example configured to rescore all records.
```
        "ReprocessComment":"Records matching query are set processed<-false",
        "doReprocess":true,
        "reprocess":{}
    },
```
# Extensions
This allows adding an additional file of R code to add new functions.
Value should be filenames, and R code should be included in the PP-EA package.
```
    "extensions":"",
```
# Server or Rescoring Mode
The `limitNN` field controls how many records will be scored.  The value `Inf` puts the machine in server mode:  it will wait for new records to arrive (or for the `finish` or `halt` signal to be sent.)  Putting a number in there will cause the system to do that many records and stop.  Putting "ALL" in there will cause the system to score all records currently in the database and stop.
```
    "limitNNcomment":"Special value Inf runs in server mode.  Value ALL sets limits based on contents.",
    "limitNN":"ALL",
```
## Statistics Output.
`statListener` is the name of the listener which has the stats.
`statfile` is the name of the output file (note, it will do <app> substitution.
```
    "statListener":"PPStats",
    "statfile":"stats-<app>.csv"
}
```