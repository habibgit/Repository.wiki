Ansible is a radically simple IT automation platform that makes your applications and systems easier to deploy.

I have an example of using Ansible to deploy our docker containers. 
Right now I reuse the existing AWS machine, but we would like
to be able to create a new host when needed. Ansible can do this
via ec2* modules. This method is not tested yet.

Another tool is docker-machine which can bring up, down, create, destroy
hosts and deploy docker containers on them. Who can test drive it?

In my fork of this repo [interlinear/Repository](https://github.com/interlinear/Repository)

Look in ansiblePlaybooks directory.

    cd ansiblePlaybooks
    ansible-playbook -i inventory playbook.yml

Configs you need to do>

    setup your hosts in inventory
        you need to modify values in the file,
        you may use another cloud provider, just change
            ip, user, key file
            and it should work.
Caveats:

    the host be it local, aws, gce, azure should have docker-py
    installed in order to ansible to use docker remote api.
    We can walk around that, but then we won't be able to use
    ansible module docker.

I run docker as user, i.e. without sudo. To do so, add your user to docker group.

    Here is how:

         useradd -G docker your_user
         newgrp docker
TODO: let circleci run ansible.