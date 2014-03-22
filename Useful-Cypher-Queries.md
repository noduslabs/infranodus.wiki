To get the most connected statements between the two users:

     MATCH (u1:User{name:"waytorussia"}), (u2:User{name:"admin"}), (s1:Statement), (s2:Statement), s1-[:BY]->u1, s2-[:BY]->u2 WITH DISTINCT s1, s2 MATCH p=s1<-[:OF]-c-[:OF]->s2 WITH count(p) AS paths, s1, s2 RETURN s1,s2,paths ORDER BY paths DESC LIMIT 1;