### Upgrading Your Neo4J Database from 2.x to 3.x

It might happen you're running the version `2.0.x` of Neo4J and you want to upgrade it to `3.x`. Upgrade guide on Neo4J site says that you should first upgrade to the latest stable version of your branch, so in that case it would be `2.0.4`.

This, however, does not always work and I spent several hours trying to figure this problem out. Nobody from Neo4J has ever really helped — perhaps you have to be a paying customer for them to bother. In any case, it might make more sense to upgrade to the latest stable version of 2.x release, bypassing the minor releases. The latest stable release is `2.3.8` which should be available for a download here: https://neo4j.com/download-thanks/?edition=community&release=2.3.8&flavour=unix (no direct link on Neo4J site because they don't really care). So download that one and follow the steps below (also described at http://neo4j.com/docs/2.3.8/deployment-upgrading.html).

In order to do that, download the package on Neo4J site, copy it into the same folder where you have `2.0.x` installed. 

Make sure `neo4j status` your Neo4J is not running.

Copy the files (including `graph.db` folder) from the `data` folder of the old version into the `data` folder of the new version.

Make sure you also copy the custom settings from the `conf` folder, especially those files: `neo4j.properties` and `neo4j-server.properties`. Do not forget to copy authentication settings if you had them set up. Also copy any settings from `neo4j-wrapper.conf`.

*Do not* go to the `plugins` folder and copy the plugins to the new Neo4J version. Instead, copy the latest precompiled plugin for your version of Neo4J at https://github.com/neo4j-contrib/authentication-extension/tree/2.0 and copy it there.

Finally, check your `$PATH` variables and change the symlinks to the new database: `sudo ln -hfs /usr/local/Cellar/neo4j/neo4j-community-2.0.4/bin/neo4j neo4j`. Do this also for `neo4j-install` and `neo4j-shell`.

Run `neo4j start`. The database should upgrade itself. You can check which version you're running at `http://localhost:7474/db/manage/server/version`

Once you check the integrity of your database and make sure it works well you can proceed to upgrade it to version 3. The process is supposed to be automatic, but you will need to make sure you keep an eye on your settings, etc.


