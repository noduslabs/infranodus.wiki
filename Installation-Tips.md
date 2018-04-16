To install InfraNodus, to go the folder on your server / computer where you would like to install it:

`git init`

To initiate a new Git Repo

then 

`git remote add origin https://github.com/noduslabs/infranodus` 

to add this repo as your remote/origin

then

`git pull origin master`

to pull all the files into your local/master branch

then 

`git commit -a -m 'initial commit'`

(if needed, to save everything)

Then you will need to 

1. rename config.json and set the right server parameters
2. run `npm install` to add the node modules needed
3. install Neo4J database (community edition and initiate it)
4. use `pm2` tool to run InfraNodus on your server


