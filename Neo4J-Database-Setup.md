## Install the new Neo4J database

Download version > 2.0 of Neo4J from [www.neo4j.org](http://www.neo4j.org/download) and follow the installation instructions.

## Setting up database

Once the database is installed, launch it in Terminal using 
    
    neo4j launch

Then navigate to http://localhost:7474/webadmin/#/console and create indexes for the nodes:

`CREATE INDEX ON :User(name); `
`CREATE INDEX ON :User(uid); `
`CREATE INDEX ON :Concept(name);`
`CREATE INDEX ON :Concept(uid);`
`CREATE INDEX ON :Context(name);`
`CREATE INDEX ON :Context(uid);`
`CREATE INDEX ON :Statement(name);`
`CREATE INDEX ON :Statement(uid);`

Check if the indexes were created, type in the following in Terminal:

`http://localhost:7474/db/data/schema/index/`

It should display something like: 

`[ {`
  `"property_keys" : [ "name" ],`
  `"label" : "User"`
`}, {`
  `"property_keys" : [ "uid" ],`
  `"label" : "User"`
`}, {`
  `"property_keys" : [ "name" ],`
  `"label" : "Concept"`
`}, {`
  `"property_keys" : [ "uid" ],`
  `"label" : "Concept"`
`}, {`
  `"property_keys" : [ "name" ],`
  `"label" : "Context"`
`}, {`
  `"property_keys" : [ "uid" ],`
  `"label" : "Context"`
`}, {`
  `"property_keys" : [ "name" ],`
  `"label" : "Statement"`
`}, {`
  `"property_keys" : [ "uid" ],`
  `"label" : "Statement"`
`} ]`

