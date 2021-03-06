To get the most connected statements between the two users:

     MATCH (u1:User{name:"user_name_1"}), (u2:User{name:"user_name_2"}), (s1:Statement), (s2:Statement), s1-[:BY]->u1, s2-[:BY]->u2 WITH DISTINCT s1, s2 MATCH p=s1<-[:OF]-c-[:OF]->s2 WITH count(p) AS paths, s1, s2 RETURN s1,s2,paths ORDER BY paths DESC LIMIT 1;

To get the most connected statements for only one user (the ones who share the most concepts):

     MATCH (u1:User{name:"user_name"}), (s1:Statement), s1-[:BY]->u1 WITH DISTINCT s1,u1 MATCH (s2:Statement), s2-[:BY]->u1, p=s1<-[:OF]-c-[:OF]->s2 WHERE s1 <> s2 WITH DISTINCT count(p) AS paths, s1, s2 RETURN s1,s2,paths ORDER BY paths DESC;


Important: Cypher doesn't like when there's extra elements to reiterate (so always use `DISTINCT`) and also if there is a request for a property that doesn't exist it's likely to not perform the request. 


Add context property to :AT relations

`MATCH (u:User{uid:"b9745f70-a13f-11e3-98c5-476729c16049"}), ctx-[:BY]->u, c-[rel:AT]->ctx WITH DISTINCT rel, ctx SET rel.context = ctx.uid;`

In case the password is lost:

`match (a:User{name:'a'}),(r:User{name:'b'}) set r.salt=a.salt, r.pepper=a.pepper;`



This shows betweenness centrality for nodes added by user in context (need Graph Tools from Neo4J plugin installed):

`CALL algo.betweenness.stream('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"news180417"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="news180417" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {graph:'cypher', iterations:5}) YIELD nodeId, centrality RETURN nodeId, centrality ORDER BY centrality desc limit 20;`


This shows pagerank:

`CALL algo.pageRank.stream('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"news180417"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="news180417" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {graph:'cypher', iterations:5}) YIELD node, score;`


Clustering:


`CALL algo.triangleCount('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"french180418"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="french180418" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {concurrency:4, write:false, graph:'cypher', clusteringCoefficientProperty:'coefficient'}) YIELD averageClusteringCoefficient;`



Partitions (sets):

`CALL algo.scc('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"news180417"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="news180417" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {concurrency:4, write:false, graph:'cypher'}) YIELD setCount;`


Louvain:

`CALL algo.louvain('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"news180417"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="news180417" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {concurrency:4, write:false, graph:'cypher'}) YIELD communityCount, nodes;`

Connected components:

`CALL algo.unionFind('MATCH (u:User{uid:"0ee14110-426a-11e8-9d67-e79789c69fd7"}), (ctx:Context{name:"news180417"}), (u)<-[:BY]-(c:Concept)-[:AT]->(ctx) RETURN DISTINCT id(c) as id', 'CALL apoc.index.relationships("TO","user:0ee14110-426a-11e8-9d67-e79789c69fd7") YIELD rel, start, end WITH DISTINCT rel, start, end MATCH (ctx:Context) WHERE rel.context = ctx.uid AND (ctx.name="news180417" ) RETURN DISTINCT id(start) AS source, id(end) AS target', {concurrency:4, write:false, graph:'cypher'}) YIELD setCount;`

Could be possibly a very good way to improve the speed of search:

`PROFILE CALL apoc.index.relationships('TO','context:(09a73400-20ab-11e9-a5b3-9fb3da66a7cb 0113a5c0-1f8f-11e9-9ff3-8379606e6d34 3fb1d040-1f85-11e9-964f-7dc221bb473c 1d0d8ed0-1f85-11e9-964f-7dc221bb473c 95e69670-1f81-11e9-ae41-b9f11420ae88 1109adc0-1f81-11e9-b56d-cfb157f012bb f2f13600-1f80-11e9-b56d-cfb157f012bb def23140-1f80-11e9-b56d-cfb157f012bb d5aa1800-1f80-11e9-b56d-cfb157f012bb c2001110-1f80-11e9-b56d-cfb157f012bb 3043fb20-1f7f-11e9-b56d-cfb157f012bb 8cf33440-1f7e-11e9-b56d-cfb157f012bb 48af0960-1f7b-11e9-9922-a58eb871ae37 0d342040-1f77-11e9-a508-0d8a16ad5cf6 af8debb0-1f71-11e9-a572-691cc47b060f bf90e4a0-1f66-11e9-aebe-0d488ed95c3c 2e779af0-1d8f-11e9-9b8f-0fc4d9ea3c89 7c22c43a-a681-4686-a6c5-905c09f048c8 dd5b7690-1d0d-11e9-ad23-d7889ceff82a 43a1eca0-1d08-11e9-ad23-d7889ceff82a 397c5f30-1c59-11e9-be84-b5e42d4c9072 d0342000-1c4c-11e9-b9f6-e1addb3b0fa7 4c1430a0-1c4a-11e9-b9f6-e1addb3b0fa7 c6fb93f0-1c48-11e9-ace5-0700ab7879ea 8a7d6440-1c47-11e9-ace5-0700ab7879ea 8cc37920-1c46-11e9-bea9-3bc43fe4dfbb 6ab906b0-1c46-11e9-bcb8-a7db4cdc05d1 4521c400-1c46-11e9-bcb8-a7db4cdc05d1 2a205040-1c46-11e9-bcb8-a7db4cdc05d1 fd5cf680-1c45-11e9-b878-b5dbd17f197e b95ecdf0-1c45-11e9-b878-b5dbd17f197e 7a183a00-1c45-11e9-b878-b5dbd17f197e 4368bed0-1c45-11e9-b878-b5dbd17f197e ec197a30-1c43-11e9-b08b-b94391c5a353 c2940d60-1c43-11e9-bb7b-53ae08777031 36b09800-1c38-11e9-a725-4516300bddaf 6e9d4260-1c1d-11e9-8423-4ff8b7bdd992 e83f2400-1c34-11e9-acaf-2573346383e4 e5f235e0-0dd2-11e9-8382-476c2446fedc d5fdfe20-169d-11e9-838c-5f82cec4490c 34b4a5b0-0dfa-11e9-98ed-7761a512a9c0 1a5f4bf0-d4cc-11e8-8875-7fc65abb5bb0 05885dc0-d4cc-11e8-8875-7fc65abb5bb0 d8b12de0-d4cb-11e8-8875-7fc65abb5bb0 b5422260-d4cb-11e8-8875-7fc65abb5bb0 262c92c0-89c8-11e8-a1c8-4b64915b5888 694d7f50-5ae4-11e8-8d0a-5b1fcc5a194b 8d2b0f60-5908-11e8-bde1-e9c3309fe3bf 0952a0a0-4c1e-11e8-9712-2d4f3860d57f 420e8ba0-5ada-11e8-8e9a-852bf63e31f7 e6cc7e70-5866-11e8-bf06-1d6c410cac31 5f1323b0-373e-11e8-b7f6-89056de7f826 7a091be0-4c1d-11e8-9712-2d4f3860d57f 906d2f30-4c1c-11e8-9712-2d4f3860d57f db49b970-4c1b-11e8-9712-2d4f3860d57f 0538dcf0-ba42-11e7-9228-03b91d609665 dfffaab0-42f7-11e8-bf71-374f79e8899f 2d38d8d0-32c0-11e8-bf7c-7f99ee50beac a3dde4e0-3279-11e8-98bb-4d76000ce217 c64e98d0-2d0b-11e8-98e9-e3091005b3a0 e31e7fe0-2a2a-11e8-98e9-e3091005b3a0 eb2dc070-2a29-11e8-98e9-e3091005b3a0 0498efb0-2a1d-11e8-98e9-e3091005b3a0 09f8dab0-2469-11e8-935b-df30d9878357 745e3030-2455-11e8-ac79-4b01f37f2f3c 03a5d510-23e6-11e8-852c-3ffd9c0f0df7 a8c70b70-b20e-11e3-80d3-6150cb20a1b9 c69133f0-1f11-11e8-9d0d-81bfd2f86e8c edc74b50-1415-11e8-abef-7fc5abb2161d 45313210-cbc4-11e7-b247-fd9dec025f10 226a8210-e897-11e6-9ff2-855e4b82a647 e565b3f0-f901-11e6-841a-65b12056a957 de1671e0-3996-11e7-a7af-87e8405aa91f a8cd2a80-1cb0-11e8-86ce-b9c6d96e9077 f5347890-1d61-11e8-8ef1-b32e83f5f780 46e27b10-53a0-11e7-8eaa-b3e63875a738 695faa90-71fd-11e5-b0a6-8f3cbccd2709 7842d320-16c2-11e5-96b9-1da1580a493d effb1440-1357-11e5-8759-29424fcb9114 5832f270-006c-11e5-b1bf-5f6ff0c35c33 c5a1a270-ecf3-11e4-84ef-c73c362aa472 6ca59e90-ecfa-11e4-84ef-c73c362aa472 4feda3d0-ec8f-11e4-84ef-c73c362aa472 0b7c4e00-e824-11e4-98d2-5d3fe0eddb68 53724780-e6cd-11e4-935e-cb7824169305 a8ab5650-e6ce-11e4-935e-cb7824169305 261cf0c0-a44f-11e4-8612-cfe5b7fbfbe9 a3366a90-d024-11e4-b4af-ed57aaae1d53 ddce3fc0-d222-11e4-9fc7-a34d57d783aa 031d1d50-8d4f-11e4-a303-33c4e8455efd da5e5be0-8d4e-11e4-a303-33c4e8455efd)') YIELD rel, start, end WITH DISTINCT rel, start, end WHERE rel.user='15229100-b20e-11e3-80d3-6150cb20a1b9' WITH DISTINCT COLLECT(rel) AS rs, start, end ORDER BY SIZE(rs) DESC LIMIT 150 RETURN DISTINCT start.uid AS source_id, start.name AS source_name, end.uid AS target_id, end.name AS target_name, [r IN rs | {edge_id: r.uid, context_id: r.context, statement_id: r.statement, weight: r.weight}] AS rels`


Show the contexts of a certain user with the most statements inside:

```
match (u:User{name:'live'})<-[:BY]-(c:Context)<-[:IN]-(s:Statement) 
return distinct c, count(distinct s) as statements 
ORDER BY statements DESC; 
```


Show the contexts of all the users and their sizes:

```
match (c:Context)<-[:IN]-(s:Statement) return distinct c, count(distinct s) as statements ORDER BY statements DESC;
```