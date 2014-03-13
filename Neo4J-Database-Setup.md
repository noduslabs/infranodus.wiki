These instructions will lead you through setting up your own local version of Neo4J graph database for use with InfraNodus.


### Install the new Neo4J database

Download version > 2.0 of Neo4J from [www.neo4j.org](http://www.neo4j.org/download) and follow the installation instructions.

### Setting up database

Once the database is installed, launch it in Terminal using 
    
    neo4j launch

Then navigate to http://localhost:7474/webadmin/#/console and create indexes for the nodes:

    CREATE INDEX ON :User(name); 
    CREATE INDEX ON :User(uid); 
    CREATE INDEX ON :Concept(name);
    CREATE INDEX ON :Concept(uid);
    CREATE INDEX ON :Context(name);
    CREATE INDEX ON :Context(uid);
    CREATE INDEX ON :Statement(name);
    CREATE INDEX ON :Statement(uid);

Check if the indexes were created, type in the following in Terminal:

    http://localhost:7474/db/data/schema/index/

It should display something like: 

    [ {
      "property_keys" : [ "name" ],
      "label" : "User"
    }, {
      "property_keys" : [ "uid" ],
      "label" : "User"
    }, 
    ...
    } ]

Add the first node by registering the first user.

### Manually deleting statements

The query below finds the statement by unique ID (s), finds all incoming and outgoing relationships of this statement (rel), finds all the concepts connected to that statement (c1, c2), finds all the relationships between these concepts made within the statement to be deleted (to), finds all the relations of these concepts to the user and to the context (by, at) created within this statement. Then the following relations: rel, by, at and to are deleted, as well as the statement itself. However, it keeps the nodes and the context intact.

    MATCH (s:Statement{uid:"9a557df0-a170-11e3-ace9-1fa4c6cf2894"}), 
    s-[rel]-a WITH rel, s MATCH c1-[:OF]->s<-[:OF]-c2, c1-[to:TO]->c2, c1-[by:BY]->u, c2-[at:AT]->ctx 
    WHERE to.statement="9a557df0-a170-11e3-ace9-1fa4c6cf2894" AND  
    by.statement="9a557df0-a170-11e3-ace9-1fa4c6cf2894" AND 
    at.statement="9a557df0-a170-11e3-ace9-1fa4c6cf2894" 
    DELETE s,rel,to,by,at;

### Securing Your Neo4J Database

You may want to secure your Neo4J database, so the access to it is available only with a login/password.

This plugin is good: [Neo4J Authentication Plugin](https://github.com/neo4j-contrib/authentication-extension/tree/2.0) - Make sure you use the version for 2.0 database.

Just download the JAR file (the link at the bottom of README.md) copy it to your `neo4j-2.0/plugins` directory (make sure the database is not running - do a `neo4j status` check). Then go to `conf/neo4j-server.properties` and add the following lines at the bottom:

> `# USER AUTHENTIFICATION FOR DB`
> `# https://github.com/neo4j-contrib/authentication-extension/tree/2.0`

> org.neo4j.server.credentials=admin_username:admin_password
> org.neo4j.server.thirdparty_jaxrs_classes=org.neo4j.server.extension.auth=/auth 

As the final step, log in your SSH and add a user for your app (so it's not the same as admin above):

      curl --user username:password -d "user=username1:password1" http://localhost:PORT_NUMBER/auth/add-user-rw

To check if the user was added:

     curl --user username:password http://localhost:7474/auth/list -u admin_username:admin_password


