# Elevator pitch
**FOR:** 
* Tech people.

**WHO:** 
* need to understand
* make decisions and explain.

**THE:** 
* topo
* treasure map
* rumour mill.

### IS A: Living interactive, queryable visual map of an organisation's software systems - what they are, how they are grouped together, and how they relate to each other.

**THAT IS:**
1. a rumour mill; an automated aggregator that can combine together multiple overlapping sources of data to build a trustworthy repository of system information. These might include traditional CMDBs, service registries, even source repositories and monitoring tools. 
2. a visualisation tool that allows users to interactively navigate the system information and answer questions.

**UNLIKE:** 

* Hand drawn whiteboard diagrams, network diagrams, or  a (CMDB) configuration management DB's

**IS NOT:**
* A live observability tool.
* Critical system
* An independent system of record. (single source of truth)



# Coding

## Setting up your local test database
* To setup your test database with stub data; run ```yarn docker-local up``` navigate to http://localhost:7474/browser/ and login with the default user with ```test``` as the password.

* There is a Neo4j command prompt at the top of the page and the scripts to run can be found in the seedDb.txt file inside the db folder of the repository. The scripts are labelled.



## Current good to knows
* We want to write typescript files (the js files need to be converted, please no more js files)
* All files should have a header about the licence (if missing please add)
* To run integration tests a database needs to be running