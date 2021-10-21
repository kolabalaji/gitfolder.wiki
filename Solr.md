# Solr

## Popular search engine:
Solr is highly reliable, scalable and fault tolerant, providing distributed indexing, replication and 
load-balanced querying, automated failover and recovery, centralized configuration and more. 
Solr powers the search and navigation features of many of the world's largest internet sites.

## Installation

1. Download .zip file from this url: https://solr.apache.org/downloads.html

Solr 8.10.1 
Solr 8.10.1 is the most recent Apache Solr release.


Binary releases: solr-8.10.1.tgz [PGP] [SHA512] / solr-8.10.1.zip [PGP] [SHA512]

Download .zip or .tgz file as per your environment.

## Resource url for Tutorials/Docs/Helm Charts/Books/Videos/Presentations
https://solr.apache.org/resources.html

## Recommended to download solr .pdf file 

To install solr on Mac. Pre-requisite is Java version 8 or above.

balaji:Downloads mac$ cd solr-8.10.1/
balaji:solr-8.10.1 mac$ ls
CHANGES.txt		README.txt		docs
LICENSE.txt		bin			example
LUCENE_CHANGES.txt	contrib			licenses
NOTICE.txt		dist			server

## $ ./bin/solr -e techproducts    ### To start Solr with existing example application (techproducts)

*** [WARN] *** Your open file limit is currently 2560.  
 It should be set to 65000 to avoid operational disruption. 
 If you no longer wish to see this warning, set SOLR_ULIMIT_CHECKS to false in your profile or solr.in.sh
*** [WARN] ***  Your Max Processes Limit is currently 1392. 
 It should be set to 65000 to avoid operational disruption. 
 If you no longer wish to see this warning, set SOLR_ULIMIT_CHECKS to false in your profile or solr.in.sh
Creating Solr home directory /Users/mac/Downloads/solr-8.10.1/example/techproducts/solr

Starting up Solr on port 8983 using command:
"bin/solr" start -p 8983 -s "example/techproducts/solr"

*** [WARN] *** Your open file limit is currently 10240.  
 It should be set to 65000 to avoid operational disruption. 
 If you no longer wish to see this warning, set SOLR_ULIMIT_CHECKS to false in your profile or solr.in.sh
*** [WARN] ***  Your Max Processes Limit is currently 1392. 
 It should be set to 65000 to avoid operational disruption. 
 If you no longer wish to see this warning, set SOLR_ULIMIT_CHECKS to false in your profile or solr.in.sh
Waiting up to 180 seconds to see Solr running on port 8983 [|]  
Started Solr server on port 8983 (pid=1879). Happy searching!

      
Created new core 'techproducts'
Indexing tech product example docs from /Users/mac/Downloads/solr-8.10.1/example/exampledocs
SimplePostTool version 5.0.0
Posting files to [base] url http://localhost:8983/solr/techproducts/update using content-type application/xml...
POSTing file mem.xml to [base]
POSTing file ipod_video.xml to [base]
POSTing file ipod_other.xml to [base]
POSTing file sd500.xml to [base]
POSTing file monitor2.xml to [base]
POSTing file vidcard.xml to [base]
POSTing file mp500.xml to [base]
POSTing file monitor.xml to [base]
POSTing file manufacturers.xml to [base]
POSTing file hd.xml to [base]
POSTing file money.xml to [base]
POSTing file utf8-example.xml to [base]
POSTing file gb18030-example.xml to [base]
POSTing file solr.xml to [base]
14 files indexed.
COMMITting Solr index changes to http://localhost:8983/solr/techproducts/update...
Time spent: 0:00:00.692

Solr techproducts example launched successfully. Direct your Web browser to http://localhost:8983/solr to visit the Solr Admin UI