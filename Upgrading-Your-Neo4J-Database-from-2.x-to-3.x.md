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

If you're upgrading to 2.3.x Neo4J has its own authentication, so you would need to forget about your auth plugins and remove those settings from the .conf files above and instead use the Neo4J authentication functionality. 

You will either need to change user/password in Neo4J (e.g. via their browser interface or the shell) or if you're testing the upgrade on your local machine just change the user/password to `neo4j/neo4j` (the default setting).

To change the password for the main `neo4j` user using shell use

`curl -H "Content-Type: application/json" -XPOST -d '{"password":"ANY_NEW_PASSWORD"}' -u neo4j:neo4j http://localhost:27390/user/neo4j/password`

You could then check which database you're running (plus if your user/password was set):

`curl -i -H "Accept: application/json" -H "Content-Type: application/json" -X GET  -u neo4j:ANY_NEW_PASSWORD http://localhost:27390/db/manage/server/version`


Finally, check your `$PATH` variables and change the symlinks to the new database: `sudo ln -hfs /usr/local/Cellar/neo4j/neo4j-community-2.0.4/bin/neo4j neo4j`. Do this also for `neo4j-install` and `neo4j-shell`.

You might want to make the first run with `neo4j console` just to see what's going on the first time you start it. 

Run `neo4j start` or `neo4j start-no-wait` for Neo4J 2.3.x. The database should upgrade itself if you uncommented the parameter store_upgrade in the conf file. You can check which version you're running at `http://localhost:7474/db/manage/server/version`

There might be RAM memory issues if you're upgrading from 2.0.x to 2.3.x. In this case modify the following parameters in conf files:

`dbms.memory.pagecache.size=256m`

and
 
    dbms.memory.heap.initial_size=256
    dbms.memory.heap.max_size=256



### Upgrading Your Neo4J Database from the latest 2.x release to 3.x

Once you installed the latest 2.x release Once you check the integrity of your 2.x database and make sure it works well you can proceed to upgrade it to version 3. The process is supposed to be automatic, but you will need to make sure you keep an eye on your settings, etc.

The upgrade process is supposed to be straighforward as described on http://neo4j.com/docs/operations-manual/3.3/upgrade/deployment-upgrading/ 

However, it doesn't work to the fullest extent. 

First of all, avoid using the automatic settings migration tool — it sucks. It creates some files you don't need and Neo4J doesn't even start in that case. It took me a while to figure it out, so don't repeat the same mistake.  Unfortunately you'll have to copy the settings manually as the folks from Neo4J didn't really care to make the upgrade process automatic. By the way if you decide to use this settings migration tool it won't work on Java 7 so you might have to install Java 8. 

Follow the procedures in the link above to transfer your settings manually.

Once you did that, you need to use their database import tool to copy the DB. Use the following:

`/usr/local/Cellar/neo4j/neo4j-community-3.3.3/bin/neo4j-admin import --mode=database --database=graph.db --from=/usr/local/Cellar/neo4j/neo4j-community-2.3.8/data/graph.db/` (the first is your current neo4j path, the second is your latest stable 2.x Neo4J release)

It will take a while and your database should hopefully be copied. Verify.

Then go to `conf/neo4j.conf` and uncomment (activate) `dbms.allow_upgrade=true`

Then change the path to your `neo4j` in `.bashrc` file: 

`nano ~/.bashrc`

change 2.3.8 or whatever version you used to 3.3.3

Close the file, just in case `source ~/.bashrc` and just in case quit and start terminal again. Verify your `$PATH` variable to make sure you point to the new version of `neo4j`. 

Then run `neo4j console` (or just in case to make sure you start the right version `path/to/your/neo4j/neo4j console`

The migrating process will (hopefully) start. 

Once it is done, check your DB on `http://localhost:7474` (or any port you set up on your hosting)

The next step is to set up users correctly. 
Use the instructions here: https://neo4j.com/docs/operations-manual/current/reference/user-management-community-edition/

Basically you first need to change the default password of the database from `neo4j/neo4j` to something a bit more protected. Then you need to create the new user for your (InfraNodus) app (using the instructions above through `cypher-shell`)

**NOTE** 
that because of a bug in `node-neo4j` module (which will be deprecated soon) if you use something like "#" in your password the module won't work. So set up something else please.

If you want to use your web browser to access Neo4J remotely, you will need to enable those ports on your machine / hosting provider (in Webfaction you need to create a new Custom app with an open port), then you need to enable those ports (and `bolt` connections) in your `neo4j.conf` file.

The next step is to install `APOC` tools and to port your automatic indexes from Neo4J 2.x to Neo4J 3.x otherwise InfraNodus will not work properly.

Here's a description of how you can do that: https://github.com/noduslabs/infranodus/wiki/Setting-up-Automatic-Indexing-in-Neo4J-3.x


### Some notes on Neo4J settings on hosting, e.g. WebFaction

In order to be able to access Neo4J through your browser remotely, you would need to first open the Neo4J ports on your server.

If you're using WebFaction, you need to set new Static applications that point to ports, then open those ports, and write down the IP and the ports used. 

Then you need to add the settings in `neo4j.conf`:

`dbms.connectors.default_listen_address=0.0.0.0`
(you need to put your external IP there) 

`dbms.connector.bolt.enabled=true`

`dbms.connector.bolt.listen_address=:11111`
(where 1111 is the address you get

You would also need to uncommend this for http and https ports:
`dbms.connector.http.listen_address=:222222`

(if it's different than the default 7474)

Mind you, once you activate that you will only be able to access your database with `cypher-shell` if you start it like this:

`cypher-shell -a bolt://0.0.0.0:11111`

where 0.0.0.0 is your external IP address and 11111 is your port.

**HOWEVER**

then if you want InfraNodus to run, you need to comment 

`# dbms.connectors.default_listen_address=0.0.0.0`

and

`# dbms.connector.bolt.listen_address=:11111`

Otherwise `localhost` won't work and if the port is uncommented you will not be able to connect through the default bolt port.


### Neo4J backup

If you have the enterprise edition you can use `neo4j-backup` tool in the live mode. See more in Neo4j docs on that.

The community edition backup can only be performed in offline mode: e.g. you need to shut down Neo4J.

To do that, go to the Neo4J folder in your system and type in 
`neo4j stop`

Check with 
`neo4j status` 

Then:

`cd data/databases`

`tar -zcf graph.db.tar.gz graph.db/`

If your DB is big and you want to trace the progress add 
`--checkpoint=10000 --checkpoint-action="echo=Hit %s checkpoint #%u"`

Once that is done, verify if the file exists:

`ls -l`

and start the DB again

`neo4j start`

and copy the resulting file to your local machine or any other server, e.g. 

`scp -r noduslabs@wf-xx-xx-xx-xx.webfaction.com:~/neo4j-community-x/data/databases/graph.db.tar.gz ~/Documents/Backups/`


### Setting Up Users ###

For Neo4J 3.x versions you need to set up the users also:


`CALL dbms.security.listUsers();`

Lists all existing users.

`CALL dbms.changePassword('new_pass');`

Changed the password for the current user

`CALL dbms.security.createUser('user_name', 'abracadabra')`

Changes the password for any users

You might have to finish with this:
`CALL dbms.security.addRoleToUser('architect','user_name');`