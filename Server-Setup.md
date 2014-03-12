The recommendations below are for setting up your own InfraNodus app running on Node.Js and Neo4J on a server. We will use WebFaction as an example.

### 1. Set up an account on WebFaction

* Log into your WebFaction admin panel using your browser;
* Create a domain;
* Create an application with Node.Js pre-installed (they have this option);
* Create a website that is hosted on that domain and runs that application;


### 2. Setting up Node

* Using ssh log in to your server through Terminal:
>     ssh username@serverNUMBER.webfaction.com

(if you don't yet have an SSH key, [check out a SSH setup guide here](https://docs.webfaction.com/user-guide/access.html)) 

* Once logged in, 
>     cd webapps/your_app_name

* Make Node (which is in the bin root folder) accessible anywhere (otherwise you'll have to use ./bin/node instead of simply node)
>     export PATH=$PWD/bin:$PATH

* The app is probably already started (running hello-world.js script) so let's stop it
>     stop app

* Set the `process.env.PORT` parameter globally to the right value (available in WebFaction CP)
>     export PORT=28721

* Get into the folder where you want to install infranodus and get the master branch of repo:
>     git clone https://github.com/noduslabs/infranodus.git
(this will also create an origin)

• The repo doesn't have a configuration file, which you might want to create if you want to adjust Neo4j port, username, password parameters and set up the invite-only registration:
>     nano config.json

and then 

      {
          "neo4j":  {
              "host": "localhost:7474",
              "username": "infranodus",
              "password": "SaltAndPepper81"
          },
          "secrets": {
              "invitation": "pwsym50"
          }
      }
 

dfsa
