### A miniature project

It is assumed that you know the minor steps of creating a repository on github, docker, etc., but links will be included for those who are not acquainted with the systems. All repositories must be public.

#### Setting up github

Create an account at www.github.com and create a repository. 
Remember to create a folder on your computer where the repository will be saved locally.
>https://help.github.com/articles/creating-a-new-repository/

#### Setting up docker

Create an account at www.docker.com and create a repository. Click on your username -> My Repositories -> Add Repository

#### Creating the project

As a kick start we will retrieve an already existing project on github. Here is a project that includes a simple application: https://github.com/Manlulu/uka .  The app simply adds a random document to a database and removes it if you have the ID. Download the zipped project and copy the contents of the folder uka-master to your repository. We want the project to be in the root directory so make sure that the only folders that are kept are src and .idea. There are some files that are not necessary, so delete the following items: 

* Deploy.sh
* Dockerrunn.aws.json
* Git fil push  doom.txt
* Circle.yml

There is also some code that must be edited. Navigate to src > main > java > Controller and open DatabaseSetup.java. We will remove some properties in this file. Delete the following lines:

* .setUserName(…)
* .setPassword(…)

You must also edit the protocol to “http” and the host to “localhost”. Save the file and navigate back to the root folder of your git project.

You can also delete or edit all the files inside the test folder. These are not perfect tests and should not be looked at as god objects.

#### Understanding the Dockerfile

Open the Dockerfile. The first line is what base image we will be using for our application. Wildfly is a lightweight server that can run .war files. The add line simply moves a .war file that we will create later to the appropriate folder in the image. Expose tells docker what port the image should expose and cmd is the standard commands that must be run for wildfly to work.

#### Creating a circle.yml file

The next step is to create a .yml file that will let Circle CI interpret what we want to do when building our application. This step should be done before linking Circle CI to your github repository if you want a clean build history. Copy the following script into your circle.yml file:

    machine:
        services:
            - docker
            - couchdb

    dependencies:
        override:
            pre:
                - mvn clean install
            post:
                - docker build -t dockerhubUsername/yourRepository .

    deployment:
        hub:
            branch: master
            commands:
                - docker login -e $YourDockerhub@Email.address -u DockerhubUsername -p $DOCKER_PASS
                - docker push dockerhubUsername/yourRepository

It is important to check that there are no tabs included in the file as Circle CI will not recognize it and complain. Remember to change all the fields that require a username or repository name. Leave $DOCKER_PASS as it is and it will be explained later.

Push the changes to github!

#### Setting up Circle CI

Create an account at www.circleci.com with github. Next we will add a github project that Circle CI will listen to. If the window has not popped up automatically, press the + symbol (Add projects) to the left of the screen. Choose your account, then press build project on the repository that you created earlier. You should see the icon change and it should say that it is starting its first build. Next you have to click on project settings > Environmental variables. Enter DOCKER_PASS in the name field, and your docker hub password in the value field. Your first build will probably fail since this was not done before the build, but you can close the project settings, click on the build running and cancel it. Then click on rebuild. If all has gone well then the build should go green and you can find an image in your dockerhub repository. Check out part 2 to learn how to deploy this to an Ubuntu server. 
