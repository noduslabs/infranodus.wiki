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