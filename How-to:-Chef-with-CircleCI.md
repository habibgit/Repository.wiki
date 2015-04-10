In this tutorial we will set up Circle CI to use chef and automatically deploy our new images automatically. This way we do not have to add three new SSH commands for each server each time we want a new one. By following this tutorial it is assumed that you have already followed “How to: CI CD” and “How to: Chef”.

####Setting up Circle CI

The first step to integrating Chef with Circle CI is to add a few private keys. This will be done the same way as in “How to: CI CD”. Navigate to your project settings and SSH Permissions. As hostname we will write chef and paste your username.pem key content (located at chef-repo/.chef) into the field bellow. We will also need to add your private key that connects to the server on Microsoft Azure. Call that key server. It is not currently documented in Circle CI, but keys added to SSH Permissions will be added to ~/.ssh/id_nameYouGaveIt at every build.

####Editing the circle.yml file

Next we will open the circle.yml file. Add the sudo line to your code:

    dependencies:
        override:
        pre:
            - sudo apt-get update; sudo apt-get install chef
            - mvn clean install
        post:

You will also need to add the actual knife command to the bottom, removing the ssh code. Remember that Circle is tab sensitive so use spaces.

    deployment:
        production:
            branch: master
            commands:
                - docker login -e $adriano.stewart@accenture.com -u adrianojs -p $DOCKER_PASS
                - docker push adrianojs/my_app
                - cd chef-repo; knife ssh "role:app" "sudo chef-client" --key ~/.ssh/id_chef -x username -i ~/.ssh/id_server -a public_hostname

That is all that is needed. Push a change to your git repository and Circle CI should install chef and run the knife ssh command, updating your server(s).

