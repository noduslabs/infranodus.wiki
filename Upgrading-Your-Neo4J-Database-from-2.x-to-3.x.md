### Upgrading Your Neo4J Database from the latest 2.0.x release to the latest 2.x release

Neo4J claims they tried to make the upgrade process as smooth as possible, but it's simply not true. They should have really written it's a real pain-in-the-ass and they didn't bother to make it any easier. Hopefully with the advice below it won't take you as long as it took me to do it as there's nobody from Neo4J who's going to help you with this.

It might happen you're running the version `2.0.x` of Neo4J and you want to upgrade it to `3.x`. Upgrade guide on Neo4J site says that you should first upgrade to the latest stable version of your branch, so in that case it would be `2.0.4`.

This, however, does not work and I spent several days trying to figure this out. Nobody from Neo4J has ever really helped — perhaps you have to be a paying customer for them to bother. In any case, it might make more sense to upgrade to the latest stable version of 2.x release, bypassing the minor releases. 

The latest stable 2.x release is `2.3.8` which should be available for a download here: https://neo4j.com/download-thanks/?edition=community&release=2.3.8&flavour=unix (no direct link on Neo4J site because they don't really care). So download that one and follow the steps below (also described at http://neo4j.com/docs/2.3.8/deployment-upgrading.html).

In order to do that, download the package on Neo4J site, copy it into the same folder where you have `2.0.x` installed. 

Make sure `neo4j status` your Neo4J is not running.

Copy the files (including `graph.db` folder) from the `data` folder of the old version into the `data` folder of the new version.

Make sure you also copy the custom settings from the `conf` folder, especially those files: `neo4j.properties` and `neo4j-server.properties`. Also copy any settings from `neo4j-wrapper.conf`.

If you had an authentication plugin set up and you're upgrading to 2.0.x or 2.1.x then you can download the compiled JARs at https://github.com/neo4j-contrib/authentication-extension/tree/2.0 and copy it there.
If you're upgrading to 2.3.x Neo4J has its own authentication, so you would need to forget about your auth plugins and remove those settings from the .conf files above and instead use the Neo4J authentication functionality. You will either need to change user/password in Neo4J (e.g. via their browser interface or the shell) or if you're testing the upgrade on your local machine just change the user/password to `neo4j/neo4j` (the default setting).

Finally, check your `$PATH` variables and change the symlinks to the new database: `sudo ln -hfs /usr/local/Cellar/neo4j/neo4j-community-2.0.4/bin/neo4j neo4j`. Do this also for `neo4j-install` and `neo4j-shell`.

Run `neo4j start`. The database should upgrade itself if you uncommented the parameter store_upgrade in the conf file. You can check which version you're running at `http://localhost:7474/db/manage/server/version`


### Upgrading Your Neo4J Database from the latest 2.x release to 3.x

Once you installed the latest 2.x release Once you check the integrity of your 2.x database and make sure it works well you can proceed to upgrade it to version 3. The process is supposed to be automatic, but you will need to make sure you keep an eye on your settings, etc.

The upgrade process is supposed to be straighforward as described on http://neo4j.com/docs/operations-manual/3.3/upgrade/deployment-upgrading/ 

However, it doesn't work. 

First of all, avoid using the automatic settings migration tool — it sucks. It creates some files you don't need and Neo4J doesn't even start in that case. It took me a while to figure it out, so don't repeat the same mistake.  Unfortunately you'll have to copy the settings manually as the folks from Neo4J didn't really care to make the upgrade process automatic. By the way if you decide to use this settings migration tool it won't work on Java 7 so you might have to install Java 8. 

Once you did that, you need to use their database import tool to copy the DB. Use the following:

`/usr/local/Cellar/neo4j/neo4j-community-3.3.3/bin/neo4j-admin import --mode=database --database=graph.db --from=/usr/local/Cellar/neo4j/neo4j-community-2.3.8/data/graph.db` (the first is your current neo4j path, the second is your latest stable 2.x Neo4J release)

It will take a while and your database should hopefully be copied.

Then go to `conf/neo4j.conf` and uncomment (activate) `dbms.allow_upgrade=true`

Then run `neo4j console`

The migrating process will (hopefully) start. 

Once it is done, check your DB on `http://localhost:7474` 

## Adding Automatic Relationship Indexing in Neo4J 3.x ##
The nodes are automatically indexed. However, the relationships are not. This used to be possible in Neo4J 2.x but not in Neo4J 3.

In order to index them manually we need to add the relevant APOC plugin for Neo4J and set triggers up. (Download the `jar` file into the plugin folder and restart database).

InfraNodus relies on relationship property query to speed up complex requests. Therefore, we need to index the following properties on relationships: `user`, `statement`, `context` and `gapscan`. We do this by running this on Neo4J (browser or shell) — Note, it might take lots of memory resources to index all the relationships (e.g. if you have millions) so an option could be to do it on a development server and then copy the database back to the production.

`MATCH ()-[r]->() CALL apoc.index.addRelationship(r,['user','context','statement','gapscan']) RETURN count(*);`

Check if the indices were created (should be 5 different indices each with the name that corresponds to the type of relationship `IN`, `TO`, `BY`, `OF`, `AT`.

`CALL apoc.index.list();`


Then you need to change the `START` queries (if you have them)

from something like 

`START rel=relationship:relationship_auto_index(user='userid') WHERE TYPE(rel)='TO' WITH DISTINCT rel MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="neo4j3" ) RETURN DISTINCT STARTNODE(rel).uid AS source_id, STARTNODE(rel).name AS source_name, ENDNODE(rel).uid AS target_id, ENDNODE(rel).name AS target_name, rel.uid AS edge_id, ctx.name AS context_name, rel.statement AS statement_id, rel.weight AS weight;`

to

`CALL apoc.index.relationships('TO','user:15229100-b20e-11e3-80d3-6150cb20a1b9') YIELD rel, start, end
WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="neo4j3" ) RETURN DISTINCT start.uid AS source_id, start.name AS source_name, end.uid AS target_id, end.name AS target_name, rel.uid AS edge_id, ctx.name AS context_name, rel.statement AS statement_id, rel.weight AS weight;`

Finally, add the following into `neo4j.conf` file:

`apoc.trigger.enabled=true` to enable triggers.

Then run the following query (may have to be adjusted depending on your datastructure) to add a trigger that indexes all the relationships by 4 properties when they are added:

`CALL apoc.trigger.add('RELATIONSHIP_INDEX',"UNWIND {createdRelationships} AS r   
MATCH ()-[r]->() CALL apoc.index.addRelationship(r,['user','context','statement','gapscan']) RETURN count(*)", {phase:'after'})`

Then run the following queries to add a trigger that indexes all the relationships when they are removed:

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_TO',"UNWIND {deletedRelationships} AS r MATCH ()-[r:TO]->() CALL apoc.index.removeRelationshipByName('TO',r) RETURN count(*)", {phase:'after'})

CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_AT',"UNWIND {deletedRelationships} AS r MATCH ()-[r:AT]->() CALL apoc.index.removeRelationshipByName('AT',r) RETURN count(*)", {phase:'after'})

CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_BY',"UNWIND {deletedRelationships} AS r MATCH ()-[r:BY]->() CALL apoc.index.removeRelationshipByName('BY',r) RETURN count(*)", {phase:'after'})

CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_OF',"UNWIND {deletedRelationships} AS r MATCH ()-[r:OF]->() CALL apoc.index.removeRelationshipByName('OF',r) RETURN count(*)", {phase:'after'})

CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_IN',"UNWIND {deletedRelationships} AS r MATCH ()-[r:IN]->() CALL apoc.index.removeRelationshipByName('IN',r) RETURN count(*)", {phase:'after'})`

And check if the automatic index was added:

`CALL apoc.trigger.list()`