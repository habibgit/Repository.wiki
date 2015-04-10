It is highly recommended going through the learn.chef.io courses for a Ubuntu machine with your own VM before following this tutorial unless you are familiar with chef. Though you probably will get Chef to work properly, it is nice to have an understanding of how the technology works.

The tutorial will assume that you have properly configured a Microsoft Windows (7) workstation. If you are unsure how to set up your Chef environment, follow the previous mentioned tutorials. The app that is used will be the one made in “How to CI-CD”, but we will not include the database so the app will not work. We will assume that “How to CI-CD” has been completed as we need the server and Circle CI 

####Pre chef configuration steps

If you already have your chef private keys and a knife.rb file, this step can be skipped. Following this step with previously set up servers will make it impossible to reconnect using chef.
Before we set up our cookbook for chef, we will need a few private keys. The first step is to go your management console. Click on the organization you will be working with and click on “Reset Validation Key” and “Generate Knife Config”. Next go to chef.io/account/password and click on “Get a New Key”. You should now have three files in your download folder:

* Username.pem
* Organization-validator.pem
* Knife.rb

Next we will add the files to your .chef folder, which if you followed the previous mentioned tutorials will be in your chef-repo folder.

####Setting up the cookbook

Open a powershell window and navigate to your chef-repo. Execute the following command:

    Chef generate cookbook cookbook/docker_test

After a few seconds chef will have set up everything needed to start coding. Since this isn’t an advanced cookbook, we will only edit two files. 
Open your metadata.rb file (chef-repo/cookbooks/docker_test/metadata.rb) and add these two lines

    depends 'docker', '~> 0.36.0'
    depends 'firewall', '~> 0.11.8'

These are two cookbooks that will be used to set up our docker server. Docker is as you understand, a readymade cookbook for using docker with chef. Firewall is a cookbook for opening ports in Ubuntu. The firewall part might not be necessary, but it is just to make sure that the port is open. If it should fail later in the tutorial, just remove/comment the code and continue.

Next we will open default.rb (chef-repo/cookbooks/docker_test/recipes/default.rb). Add the following code:

    docker_image ‘dockerUser/repository' do
        cmd_timeout 600
        action :pull
        notifies :redeploy, 'docker_container[web]', :immediately
    end

Edit dockerUser/repository to the repository created in “How to CI-CD”. If you do not have that repository you can use adrianojs/my_app. Here we are saying that docker should try to pull the image for 10 minutes. We are also telling it to notify the next part of the ruby file that we have pulled a new image and it should be redeployed immediately.
This is the same as “docker pull ...”

    docker_container 'web' do
        image ‘dockerUser/repository'
        port '80:8080'
        detach true
        container_name 'web'
    end

Here we are telling docker to start a container with the image pulled earlier, open the port 80 externally and 8080 internally, daemonizing the container and giving it the name ‘web’.
This is the same as “docker run –d –p 80:8080 –name web ...”

    firewall_rule 'http' do
        port 80
        protocol :tcp
        action :allow
    end

Here we are opening port 80 to tcp connections.

####Uploading our dependencies and cookbook to chef

Open your powershell window and navigate to chef-repo/cookbooks/docker_test/ .
Write the following commands:

    berks install
    berks upload

Here we are installing all dependencies used by the docker and firewall cookbooks and uploading them to the chef server.

Next we will create a role. By doing this now, we will be able set the role to all contacted servers and use one command to update them all.

Navigate back to chef-repo and write the following command:

    knife role create app –editor notepad

When notepad has opened, add the following text:

    {
        "name": "app",
        "description": "My perfect server",
        "json_class": "Chef::Role",
        "default_attributes": {
        },
        "override_attributes": {
        },
        "chef_type": "role",
        "run_list": [
            "recipe[docker]",
            "recipe[docker_test]"
        ],
        "env_run_lists": {
        }
    }

All nodes that are given this role will run two cookbooks, docker and docker_test. The Docker recipe installs docker on a server so you don’t have to SSH the server and tell it to install docker anymore.

We will now upload our cookbook, write the following command:

    knife cookbook upload docker_test

If you have already uploaded this cookbook and not updated the version number, it will probably fail. You can add –force to the end to upload it.

Next will contact our server and write the following command (replacing address, username, hostname and key). Knife will then install chef for us and run the recipes specified. It might be an advantage to do this on a fresh Ubuntu server set up the same way as we did in “How to CI-CD”.

    knife bootstrap address –x username -–sudo –i key –j ‘{\”public_hostname\”:\”hostname\”}’ -–node-name chef_server –run-list “role[app]”

After knife is done read the last few lines. If it looks like an error, run the command again. Once in a while it will time out due to using to long time downloading chef, docker and the image. Relax, chef and docker is probably installed and you will only have to pull the image. If not, you can visit your server and should see the application running.

If you now run the command:

    knife ssh “role:app” “sudo chef-client” –x username –i key –a public_hostname

You will see that the same process as over is running again. By only changing the address, node-name, hostname on the next server you can run knife ssh again and it will update both servers.