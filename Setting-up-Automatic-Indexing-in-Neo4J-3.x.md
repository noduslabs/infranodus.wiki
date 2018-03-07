## Adding Automatic Relationship Indexing in Neo4J 3.x ##
The nodes are automatically indexed. However, the relationships are not. This used to be possible in Neo4J 2.x but not in Neo4J 3.

In order to index them manually we need to add the relevant APOC plugin for Neo4J and set triggers up. 
https://github.com/neo4j-contrib/neo4j-apoc-procedures
(Download the `jar` file into the plugin folder and restart database).

InfraNodus relies on relationship property query to speed up complex requests. Therefore, we need to index the following properties on relationships: `user`, `statement`, `context` and `gapscan`. We do this by running this on Neo4J (browser or shell) 

— Note, it might take lots of memory resources to index all the relationships (e.g. if you have millions) so an option could be to do it on a development server and then copy the database back to the production.

`MATCH ()-[r]->() CALL apoc.index.addRelationship(r,['user','context','statement','gapscan']) RETURN count(*);`

or if the above doesn't run well (after playing around with memory settings in `neo4j.conf`) try

`MATCH ()-[r:BY]->() CALL apoc.index.addRelationshipByName('BY',r,['user','context','statement','gapscan']) RETURN count(*); `

`MATCH ()-[r:AT]->() CALL apoc.index.addRelationshipByName('AT',r,['user','context','statement','gapscan']) RETURN count(*);`

`MATCH ()-[r:IN]->() CALL apoc.index.addRelationshipByName('IN',r,['user','context','statement','gapscan']) RETURN count(*);`

`MATCH ()-[r:OF]->() CALL apoc.index.addRelationshipByName('OF',r,['user','context','statement','gapscan']) RETURN count(*);`

`MATCH ()-[r:TO]->() CALL apoc.index.addRelationshipByName('TO',r,['user','context','statement','gapscan']) RETURN count(*);`

 

Check if the indices were created (should be 5 different indices each with the name that corresponds to the type of relationship `IN`, `TO`, `BY`, `OF`, `AT`.

`CALL apoc.index.list();`

And check if they are working, e.g.

`CALL apoc.index.relationships('TO','user:15229100-b20e-11e3-80d3-6150cb20a1b9') YIELD rel WITH rel RETURN count(*)`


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

or if the above is not working, separately for each:

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_ADD_TO',"UNWIND {createdRelationships} AS r MATCH ()-[r:TO]->() CALL apoc.index.addRelationshipByName('TO',r,['user','context','statement','gapscan']) RETURN count(*)", {phase:'after'})`

AT, BY, OF, IN

Then run the following queries to add a trigger that indexes all the relationships when they are removed:

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_TO',"UNWIND {deletedRelationships} AS r MATCH ()-[r:TO]->() CALL apoc.index.removeRelationshipByName('TO',r) RETURN count(*)", {phase:'after'})`

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_AT',"UNWIND {deletedRelationships} AS r MATCH ()-[r:AT]->() CALL apoc.index.removeRelationshipByName('AT',r) RETURN count(*)", {phase:'after'})`

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_BY',"UNWIND {deletedRelationships} AS r MATCH ()-[r:BY]->() CALL apoc.index.removeRelationshipByName('BY',r) RETURN count(*)", {phase:'after'})`

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_OF',"UNWIND {deletedRelationships} AS r MATCH ()-[r:OF]->() CALL apoc.index.removeRelationshipByName('OF',r) RETURN count(*)", {phase:'after'})`

`CALL apoc.trigger.add('RELATIONSHIP_INDEX_REMOVE_IN',"UNWIND {deletedRelationships} AS r MATCH ()-[r:IN]->() CALL apoc.index.removeRelationshipByName('IN',r) RETURN count(*)", {phase:'after'})`

And check if the automatic index was added:

`CALL apoc.trigger.list()`