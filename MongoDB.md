# MongoDB Setup

## MongoDB Cloud (recommended for smaller servers)
1. Go to [MongoDB Cloud](https://cloud.mongodb.com/v2#/preferences/organizations) and make an account and an organization
1. Name your organization, choose "MongoDB Atlas" and go to next
1. Click on "Create Organization"
1. Click on "New Project" and name it something, click next and create the project
1. Click on "Build a database", choose M0 and select the closest region to the server
1. Name the cluster and click on "Create"
1. Create a secure username and password and click on create user. Remember the password for later
1. Type the IP address of the server, alternatively type `0.0.0.0/0` to allow any IP address to connect to the MongoDB Server
1. Click on "Finish and close" and then on "Connect" and "Connect your application". Save the connection string somewhere and replace `<password>` with your password

## Host yourself (Docker)
Install docker and docker-compose and run "docker-compose up" using these files: https://raw.githubusercontent.com/TheBlueBurger/BurgerPanel/master/Server/docker-compose.yml and https://raw.githubusercontent.com/TheBlueBurger/BurgerPanel/master/Server/init-mongo-user.js

You may change the password in the files