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
    CREATE INDEX ON :Context(by);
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

### Automatic indexing

**Note: this is necessary only if you're running a large database and want to ensure it's faster**

The current data model relies on relationship properties when retrieving nodes. Future implementations may shift towards a different data model, where relations will be represented as nodes, but for now this is the way it is. So it makes sense to create automatic indexing on some relationship properties that are used in queries.

In order to do that, first, make sure there is no auto_indexing set up. Then stop the database (if it's running).

Then, follow instructions on [neo4j autoindexing](http://docs.neo4j.org/chunked/stable/rest-api-configurable-auto-indexes.html), which basically say you should go to your neo4j.properties file (usually will be in /usr/Local/Cellar/neo4j/neo4j-community.../conf folder and uncomment the following lines:

     relationship_auto_indexing=true
     relationship_keys_indexable=user,context,statement,gapscan

Then check what indexes are set:

     curl -i -u 'username:password' http://localhost:7474/db/data/index/auto/relationship/status

Then...

To set up auto-indexing for relations:

     `curl -u 'username:password' -H "Content-Type: application/json" -d '{"name" : "relationship_auto_index","config" : {"type" : "fulltext","provider" : "lucene"}}' -i http://localhost:7474/db/data/index/relationship/`

-H tells curl which headers to use, 
-u provides username and password (if you're using them), 
-d tell us it's a post request and the data inside {} is json. 
-i tells curl to show the response and the link is where the POST request is directed.
(-X PUT can be used for PUT requests if needed)

Check once again if all the right relationship properties are being indexed:

`curl -i -u 'username:password' http://localhost:7474/db/data/index/auto/relationship/properties`

should output: `[ "statement", "context", "gapscan", "user" ]`


Finally, for the relationships that were created before the automatic indexing was added, you need to run the following queries using `neo4j-shell` 

     START rel=relationship(*)
     WHERE has(rel.gapscan)
     WITH rel
     SET rel.gapscan = rel.gapscan
     RETURN count(rel);

     START rel=relationship(*)
     WHERE has(rel.statement)
     WITH rel
     SET rel.statement = rel.statement
     RETURN count(rel);

     START rel=relationship(*)
     WHERE has(rel.context)
     WITH rel
     SET rel.context = rel.context
     RETURN count(rel);

     START rel=relationship(*)
     WHERE has(rel.user)
     WITH rel
     SET rel.user = rel.user
     RETURN count(rel);


To make sure it worked, list the any user's ID (if exists) and check the relations

curl -i -u username:password http://localhost:7474/db/data/index/relationship/relationship_auto_index/user/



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


### Updating Your Neo4J Database

It might happen you're running the version `2.0.x` of Neo4J and you want to upgrade it to `3.x`. Upgrade guide on Neo4J site says that you should first upgrade to the latest stable version of your branch, so in that case it would be `2.0.4`.

In order to do that, download the package on Neo4J site, copy it into the same folder where you have `2.0.x` installed. 

Make sure `neo4j status` your Neo4J is not running.

Copy the files (including `graph.db` folder) from the `data` folder of the old version into the `data` folder of the new version.

Make sure you also copy the custom settings from the `conf` folder, especially those files: `neo4j.properties` and `neo4j-server.properties`. Do not forget to copy authentication settings if you had them set up. Also copy any settings from `neo4j-wrapper.conf`.

*Do not* go to the `plugins` folder and copy the plugins to the new Neo4J version. Instead, copy the latest precompiled plugin for your version of Neo4J at https://github.com/neo4j-contrib/authentication-extension/tree/2.0 and copy it there.

Finally, check your `$PATH` variables and change the symlinks to the new database: `sudo ln -hfs /usr/local/Cellar/neo4j/neo4j-community-2.0.4/bin/neo4j neo4j`. Do this also for `neo4j-install` and `neo4j-shell`.

Run `neo4j start`. The database should upgrade itself. You can check which version you're running at `http://localhost:7474/db/manage/server/version`

Once you check the integrity of your database and make sure it works well you can proceed to upgrade it to version 3. The process is supposed to be automatic, but you will need to make sure you keep an eye on your settings, etc.


