To get the most connected statements between the two users:

     MATCH (u1:User{name:"user_name_1"}), (u2:User{name:"user_name_2"}), (s1:Statement), (s2:Statement), s1-[:BY]->u1, s2-[:BY]->u2 WITH DISTINCT s1, s2 MATCH p=s1<-[:OF]-c-[:OF]->s2 WITH count(p) AS paths, s1, s2 RETURN s1,s2,paths ORDER BY paths DESC LIMIT 1;

To get the most connected statements for only one user (the ones who share the most concepts):

     MATCH (u1:User{name:"user_name"}), (s1:Statement), s1-[:BY]->u1 WITH DISTINCT s1,u1 MATCH (s2:Statement), s2-[:BY]->u1, p=s1<-[:OF]-c-[:OF]->s2 WHERE s1 <> s2 WITH DISTINCT count(p) AS paths, s1, s2 RETURN s1,s2,paths ORDER BY paths DESC;


Important: Cypher doesn't like when there's extra elements to reiterate (so always use `DISTINCT`) and also if there is a request for a property that doesn't exist it's likely to not perform the request. 


Add context property to :AT relations

`MATCH (u:User{uid:"b9745f70-a13f-11e3-98c5-476729c16049"}), ctx-[:BY]->u, c-[rel:AT]->ctx WITH DISTINCT rel, ctx SET rel.context = ctx.uid;`

In case the password is lost:

`match (a:User{name:'a'}),(r:User{name:'b'}) set r.salt=a.salt, r.pepper=a.pepper;`