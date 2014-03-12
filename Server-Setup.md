The recommendations below are for setting up your own InfraNodus app running on Node.Js and Neo4J on a server. We will use WebFaction as an example.

### 1. Set up an account on WebFaction

-) Log into your WebFaction admin panel using your browser;
a) Create a domain;
b) Create an application with Node.Js pre-installed (they have this option);
c) Create a website that is hosted on that domain and runs that application;


### 2. Setting up Node

a) Using ssh log in to your server through Terminal:
    ssh username@serverNUMBER.webfaction.com
(if you don't yet have an SSH key, [check out a SSH setup guide here](https://docs.webfaction.com/user-guide/access.html)) 

b) Once logged in, 
   cd webapps/your_app_name

c) Make Node (which is in the bin root folder) accessible anywhere
   export PATH=$PWD/bin:$PATH


