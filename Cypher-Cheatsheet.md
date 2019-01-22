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
   RETURN u.uid;```


If the data structure is 

```:params 
  mentionsRelations: 
   [ { from: [{user:'infranodus',concept:'apple'},{user:'noduslabs', to: 'mike'}]} , {from: [{user:'deemeetree'},{user:'admin'}] }]```

