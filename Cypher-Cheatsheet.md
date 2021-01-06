Add a new property to all the nodes:

     match (u:User) SET u.loggedin = '0' ;

From StackOverflow:

[find duplicate nodes](http://stackoverflow.com/questions/16818710/neo4j-find-all-nodes-with-matching-properties)

Nice way to collect and unpack using `UNWIND`:

```UNWIND $mentionsRelations as mention 
   WITH mention
   UNWIND mention.from as user
   WITH collect(user) as us 
   UNWIND us as uss
   MATCH (u:User{name:uss.user}) 
   RETURN u.uid;
```


If the data structure is 

```
:params 
  mentionsRelations: 
   [ { from: [{user:'infranodus',concept:'apple'},{user:'noduslabs', to: 'mike'}]} , {from: [{user:'deemeetree'},{user:'admin'}] }]
```

Unwind Example:
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) AS contexts UNWIND contexts AS ctxid MATCH (s:Statement)-[:IN]-(ctx:Context{uid:ctxid}) RETURN s;
```

or

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) AS contexts UNWIND contexts AS ctxid MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(s:Statement), (s:Statement)-[:IN]->(ctx:Context{uid:ctxid}) RETURN s, ctx;
```

Set parameters:

(through the browser)

```
:params {contexts:[{id:'5be1d5f0-66cc-11ea-a326-cd92840883c7'}, {id:'190882f0-1a9c-11ea-a80c-613d0a40754e'}, {id:'9e800220-1a95-11ea-bfa5-e32834e173f0'}, {id:'9cffa3b0-1a95-11ea-bfa5-e32834e173f0'}, {id:'38ae55a0-1a95-11ea-baa1-a7cdb64c856e'}, {id:'064780a0-1a95-11ea-900c-2d56a676715c'}, {id:'c23f45f0-1a94-11ea-8f9b-9587bdb40e43'}, {id:'c0b46030-1a94-11ea-8f9b-9587bdb40e43'}, {id:'8fbd6ee0-1a94-11ea-8bdc-d54f24966f66'}, {id: 'c560edc0-1a93-11ea-a21f-814291ae88fa'}, {id: 'c3ebb2e0-1a93-11ea-a21f-814291ae88fa'}, {id: 'f82250c0-1a91-11ea-a21f-814291ae88fa'}, {id: 'f82229b0-1a91-11ea-a21f-814291ae88fa'}, {id: 'f616a240-1a91-11ea-a21f-814291ae88fa'}, {id: 'd8a624f0-1a7e-11ea-a21f-814291ae88fa'}, {id: 'd8a5fde0-1a7e-11ea-a21f-814291ae88fa'}, {id: 'd6e206c0-1a7e-11ea-a21f-814291ae88fa'}, {id: 'bc6d8630-1a7d-11ea-a4fd-f925ba853457'}, {id: 'bc080da0-1a7d-11ea-a4fd-f925ba853457'}, {id: '8a744010-1a7d-11ea-a4fd-f925ba853457'}, {id: '8a741900-1a7d-11ea-a4fd-f925ba853457'}, {id: '8a01a820-1a7d-11ea-a4fd-f925ba853457'}, {id: 'b2a2d3a0-1a76-11ea-9cb6-0dbb9785d6ca'}, {id: 'b2a2ac90-1a76-11ea-9cb6-0dbb9785d6ca'}, {id: 'b20cd530-1a76-11ea-9cb6-0dbb9785d6ca'}, {id: 'd33b2a60-1a74-11ea-ab30-614f1a0c7d91'}, {id: 'd2776530-1a74-11ea-ab30-614f1a0c7d91'}, {id: '8a41c6c0-1a6f-11ea-93b0-ffb462de1135'}, {id: '89d7e160-1a6f-11ea-93b0-ffb462de1135'}, {id: 'acc9eb20-1a63-11ea-8979-6dbb004b1896'}, {id: 'ac1bf7e0-1a63-11ea-8979-6dbb004b1896'}, {id: 'b1b4ec10-19c4-11ea-a493-c766f8c5fb73'}, {id: 'b138de40-19c4-11ea-a493-c766f8c5fb73'}, {id: '9b9a73a0-19bf-11ea-b620-99143b152005'}, {id: '393257f0-19bf-11ea-900a-f5c54aaeee09'}, {id: '38a55a30-19bf-11ea-900a-f5c54aaeee09'}, {id: 'eacb3f10-1909-11ea-8e23-114f31b7f773'}, {id: 'e9dff4b0-1909-11ea-8e23-114f31b7f773'}, {id: '84a45000-0568-11ea-ba3e-39d9ff00af5d'}, {id: 'dc142080-055f-11ea-8faa-117465689935'}, {id: '824cdcf0-cdb9-11e9-9996-55bd5c538845'}, {id: '27991b20-cdb9-11e9-9996-55bd5c538845'}, {id: '15284c10-ac7e-11e9-95d1-41f8b350e1fb'}, {id: '191fabb0-0dd2-11e9-999d-eb08d387cb70'}, {id: '35807f70-0d71-11e9-999d-eb08d387cb70'}, {id: 'f6dce9e0-d236-11e8-942d-a114d43b4a37'}, {id: '1eeeefc0-cff6-11e8-bae4-bf4d2e2a1f1d'}, {id: '66d97fa0-cff4-11e8-bae4-bf4d2e2a1f1d'}, {id: '6fb55f00-cff3-11e8-bae4-bf4d2e2a1f1d'}, {id: '0a576d20-373b-11e8-b7f6-89056de7f826'}, {id: 'fecf6940-372a-11e8-b7f6-89056de7f826'}, {id: '86b8a9d0-0cf5-11e8-8db6-192d1f0cb6ce'}, {id: '06cbb5c0-0cf3-11e8-820a-6feed2383c5b'}, {id: '40fa9320-bf71-11e3-bdbd-476fefd65326'}]} 
```

Interesting request with a call in the middle:

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) AS contexts WITH 'context:('+apoc.text.join(contexts,' ')+')' as query CALL apoc.index.relationships('BY',query) YIELD rel RETURN rel;
```

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) AS contexts WITH 'context:('+apoc.text.join(contexts,' ')+')' as query CALL apoc.index.relationships('BY',query) YIELD rel, start, end WITH DISTINCT rel, start, end RETURN COLLECT (DISTINCT start) AS entries, rel.context;
```

Faster:
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) AS contexts MATCH (s:Statement)-[rel:BY]-(u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'}) WHERE rel.context IN contexts RETURN DISTINCT s;
```

Even faster:

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH DISTINCT ctx MATCH (s:Statement)-[:IN]->(ctx) RETURN distinct s, ctx;
```

```
PROFILE UNWIND $contexts as context MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context{uid:context.id}) WITH DISTINCT ctx MATCH (s:Statement)-[:IN]->(ctx) RETURN distinct s, ctx;
```

## Interesting examples for speed:

this:
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH DISTINCT ctx MATCH (ctx)<-[:IN]-(s:Statement) RETURN distinct s, ctx;
```

is faster than 

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context)<-[:IN]-(s:Statement) RETURN distinct s, ctx;
```
because it collects distinct contexts before linking them to statements

and it's kind of the same speed but less DB hits than this:

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) as contexts MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(s:Statement)-[:IN]->(ctx) WHERE ctx.uid IN contexts RETURN distinct s, ctx;
```

which is faster than this

```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) as contexts MATCH (s:Statement)-[:IN]->(ctx) WHERE ctx.uid IN contexts RETURN distinct s, ctx;
```

because in the first case there are less Statement nodes and context nodes processed as the condition is stricter


## Unfold parameters right into the query:
```
WITH 'context:('+apoc.text.join($contexts,' ')+')' as query
WITH cons 
CALL apoc.index.relationships('TO',query) 
...
```
https://stackoverflow.com/questions/54372777/sending-parameters-to-apoc-in-cypher-neo4j

Real application:
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) as contexts WITH 'context:('+apoc.text.join(contexts,' ')+')' AS query CALL apoc.index.relationships('BY',query) YIELD rel, start, end RETURN DISTINCT start, rel LIMIT 5;
```

Checking for labels:

```
PROFILE MATCH (u:User{uid:'15229100-b20e-11e3-80d3-6150cb20a1b9'})<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) as contexts WITH 'context:('+apoc.text.join(contexts,' ')+')' AS query CALL apoc.index.relationships('BY',query) YIELD rel, start, end WHERE 'Statement' IN LABELS(start) RETURN DISTINCT start, rel;
```

Best is this (CHOSEN for several contexts): 
```
PROFILE MATCH (u:User{uid:'15229100-b20e-11e3-80d3-6150cb20a1b9'}), (u)<-[:BY]-(ctx:Context) WITH COLLECT (DISTINCT ctx.uid) as contexts WITH 'context:('+apoc.text.join(contexts,' ')+')' AS query CALL apoc.index.relationships('BY',query) YIELD start, rel WHERE 'Statement' IN LABELS(start) RETURN DISTINCT start, rel;
```

```
CALL apoc.index.relationships('IN','user:16c01100-aa92-11e3-a3f6-35e25c9775ff') YIELD start,end RETURN DISTINCT start, end;
```
or using the new Neo4j 3.5 Indexes (much slower than APOC):

```
PROFILE CALL db.index.fulltext.queryRelationships('IN','user:16c01100-aa92-11e3-a3f6-35e25c9775ff') YIELD relationship WITH DISTINCT relationship, startNode(relationship) AS start, endNode(relationship) AS end RETURN start, end;

```

and this (CHOSEN):
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'}), (u)<-[rel:BY]-(s:Statement) RETURN distinct s, rel;
```


Constructing parameters using Cypher:
```
WITH 'context:('+apoc.text.join(['aa','bb'],' ')+')' AS query RETURN query;
```

Final most efficient query that also checks if a context exists.
```
PROFILE MATCH (u:User{uid:'16c01100-aa92-11e3-a3f6-35e25c9775ff'}), 
(u)<-[:BY]-(ctx:Context) WHERE ctx.name='fdafdsfdassqw'
WITH COLLECT (DISTINCT ctx.uid) as contexts 
CALL apoc.do.when(size(contexts) > 0, "WITH 'context:('+apoc.text.join(contexts,' ')+')' AS query RETURN query", 'RETURN "context:empty" as query', {contexts:contexts}) YIELD value WITH value.query AS query 
CALL apoc.index.relationships('BY',query) YIELD start, rel WHERE 'Statement' IN LABELS(start) RETURN DISTINCT start, rel;

```


### UNWIND BUG

```
MATCH (c:Concept{name:'infranodus'}) WITH c, [1] AS list
UNWIND list AS l  WITH c RETURN c;
```

if 

```
MATCH (c:Concept{name:'infranodus'}) WITH c, [] AS list
UNWIND list AS l  WITH c RETURN c;
```

c will not be returned with no explanation of what happened


Solution:

```
MATCH (c:Concept{name:'infranodus'}) WITH c, [null] AS list
UNWIND list AS l WITH c RETURN c;
```

So to check for the emptiness:

```
MATCH (c:Concept{name:'infranodus'}) WITH c, [] AS list
UNWIND CASE WHEN list = [] THEN [null] ELSE list END as l WITH l,c RETURN l,c;
```

Another option:

```
MATCH (c:Concept) WITH c, $lists AS lists LIMIT 1
UNWIND CASE WHEN lists.about IS null THEN [null] ELSE lists END AS list RETURN list,c;
```