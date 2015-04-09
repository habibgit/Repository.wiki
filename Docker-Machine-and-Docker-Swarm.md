### What is Docker Machine?  
Docker Machine provides a simple (one-line) setup for Docker hosts in the cloud. In other words; with one command line you can create a node and install and initialize Docker on a host in the cloud.  
  
### Which (cloud) providers does Docker Machine support?  
amazonec2, azure, digitalocean, google, hyper-v, none, openstack, rackspace, softlayer, virtualbox, vmwarevcloudair, vmwarevsphere
  
### What are the drawbacks?  
As of now I've only tried this with Google cloud. This works fine, but the process requires manual interaction to finish.  
  
### How can I try it myself?  
- Download Docker Machine: https://docs.docker.com/machine/#installation
- Register at Google cloud
- In Google Developers Console > My First Project > APIs & auth > APIs > Compute Engine API - press Enable API
- To prepare for the next step, find your project ID in Google Developers Console > My First Project > Overview
- Run this command: `<DOCKER_MACHINE_EXECUTABLE> create -d google --google-project <PROJECT_ID> <DESIRED_DOCKER_MACHINE_NAME>` (Might hang on "Configuring machine...", but you can check if the node looks fine in Google Developers Console. If it does, then you can probably safely press Ctrl+C)
- Run this command: `<DOCKER_MACHINE_EXECUTABLE> env <DESIRED_DOCKER_MACHINE_NAME>`
- Run this command: `docker-machine ssh <DESIRED_DOCKER_MACHINE_NAME>`
- You're in!
  
### What is Docker Swarm?  
"Docker Swarm is native clustering for Docker. It turns a pool of Docker hosts into a single, virtual host."
More to come.