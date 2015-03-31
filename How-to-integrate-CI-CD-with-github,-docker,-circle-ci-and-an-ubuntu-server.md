## A miniature project
## Part II

So you have just created your first CI project. The next step is to deploy this project to a server. You can of course run this locally, but then the whole point of CI/CD disappears. 

### Setting up the Ubuntu server

Before we actually set up the server, you will need a SSH keyset. To do this, open your bash commando window in your project folder. Write the following line:

    ssh-keygen –t rsa –C “your@email.com”

Next it will ask for which file you want to save the key in. Give it a simple name that you will remember. When asked for a password press enter, leaving the field blank. Circle CI does not currently support encrypted keys and the key can thus not be password protected.
Navigate your browser to a hosting service (azure.microsoft.com if you want to follow the guide). Create a free account (yes, you have to give them your credit card info, but according to their FAQ they will only charge you 1$ and return it within 3-5 business days to verify you are human). After waiting for what seems like an infinite amount of time, your account will be ready.
If your background is gray, click on your username > Switch to new portal. If your background is blue and there are a bunch of tiles, you are at the right portal. The next step is to create the Ubuntu server. Click on marketplace > Virtual Machines > Ubuntu Server > Ubuntu Server 14.04 LTS. Add a hostname of your choice, a username that you can remember, choose SSH Public Key authentication and paste the content of your public key in the text field. The key should be located at the root of your git project folder (ends with .pub). Scroll to the bottom and choose a location near you. Click create and wait. 

>Alternative: 
>Click on Marketplace and search for Docker. Choose Docker on Ubuntu Server and follow the same steps as above.  >This will give you a server with Docker installed and ready to use. Having done this a few times, it never seems >to want to execute and set the server up, so I have stopped trying this. If you try this step, the next part can >be skipped.

### Installing docker on the server

I would recommend using MobaXTerm as your SSH client if you want to follow the tutorial, but other SSH clients are also acceptable (not PuTTY as they do not recognize the private key you created, and not Git Bash as it does not accept commands). Open MobaXTerm and navigate to Session > SSH. The remote host is the link to your server. This can be found if you click on your server and look for the DNS name. Check specify username and enter the username you created when creating the server. Click on Advanced SSH Settings, check Use private key and navigate to your private key found in the root of your project folder (the one not ending with .pub) and click ok. If this is the first time setting up the server, it should start automatically. If not, double click on the server in saved sessions.
 
You should now be connected to your server via SSH. The first step is to check if you have wget. Enter this into your console:

    which wget

If a path is returned, wget is installed. If not, follow a tutorial online to install it. The next step is to get updates for your Ubuntu server. Enter the following into your console:

    sudo apt-get update

Once that is done, you will have the newest security updates. The final step is to install docker:

    sudo wget -qO- https://get.docker.com | sh

To check that docker is installed you can run this command:

    docker --version

You should see the docker and build version. Now we can add some commands to your circle.yml file.

### Setting up the Circle CI

Add the following lines to your file under docker login/docker push and modify the username and link to your server. It will be the same as entered into MobaXTerm earlier. To make things easier I have already configured a database for you. You can use any CouchDB database, but the correct results cannot be guaranteed. 

    ssh user@linktoserver ‘sudo docker run -itd –p 80:8080 -p 5984:5984 --name app dockerUser/yourRepo
    ssh user@linktoserver ‘sudo docker run –itd –p 5984:5984 –name db –net=”container:app” adrianojs/couch’

You also need to edit hub (found under deployment) to production. The final step before pushing to github is to go to Circle CI and find the project settings for your branch. Click on SSH Permissions. Add the link to your server as the hostname (if left blank, all SSH connections will use this key), and copy the content of your private key to the field bellow (found in your project root folder, not ending with .pub). It should look something like this, but a bit longer:

    ----BEGIN RSA PRIVATE KEY----
    Jøklj1j23b41bhbad
    Aasfgs231alfnnqjk
    Asagsgsgsd3n5jnjk
    ----END RSA PRIVATE KEY---- 

Click submit and push your project to github. 

### Final configuration of the server

The final step is to expose the ports of the website to the internet. To do this, go to your Microsoft Azure account and enter the new portal (Check part I if you are unsure how to do this). Click on your server. If you do not find it on your “desktop”, click browse all > Virtual machines > your server.
Click on setting > Endpoints > +. Enter a descriptive name for your website (the port that will be visible) and enter 80 in public and private port. Let protocol stay on TCP. Click ok and you can visit your website. The link will be as following:

    Yourwebsite.cloudapp.net/testmaven-maven

If nothing shows up, check your Circle CI page. The build may not be done. If it is, remember it does take some time to download and start up the docker images. Wait 5 minutes and try again. 

Congratulations, you have set up your first CI/CD project. Have fun!
