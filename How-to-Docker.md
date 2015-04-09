Docker - An open platform for distributed applications for developers and sysadmins.

-> means write this code

! means	Execute

1: Commands before you have your own version

! "boot2docker start" / navigate to boot2docker folder and run "boot2docker ssh"

a) -> docker pull tpires/neo4j

b) -> docker run -it -d -v /var/lib/neo4j/data:/c/Users/YOUR_USERNAME/neo4jdocker -p 7474:7474 tpires/neo4j

2: GO TO Oracle Virtual box
! Settings -> network -> port forwarding

	Protocol: 	TCP 

	Host IP :	127.0.0.1

	Host Port:	The port you want to connect to!

	Guest IP :	

	Guest Port: 	7474

3: GO TO localhost:the_host_port_you_chose
! Add whatever you want!

4: GO TO boot2docker window

-> docker ps -a (locate ID of the container you just started) (alternative docker ps -l if it was the last container started)

-> docker commit (three/four first digits of id found) username/branch_name	##No ( ) around ID

-> docker run -itd username/branch_name /bin/bash

-> docker exec (three/four first digits of id found) bash				##No ( ) around ID

#You are now in the ubuntu of your neo4j image
-> navigate to root (repeat until you are at root) -> cd ..

-> cd etc/neo4j

-> vi neo4j-server.properties

#You have now opened the text editor
! navigate to the line where you find 	org.neo4j.server.webserver.address=(random numbers and letters)
! Edit this line to 			org.neo4j.server.webserver.address=0.0.0.0

-> Ctrl + c

-> :save neo4j-server.properties

-> Shift + Z

-> Shift + Z

-> exit

#You should now be back in docker
-> docker ps -a (locate ID of the container you just started) (alternative docker ps -l if it was the last container started)

-> docker commit (three/four first digits of id found) username/branch_name	##No ( ) around ID

-> docker run -it -d -v /var/lib/neo4j/data:/c/Users/YOUR_USERNAME/neo4jdocker -p 7474:7474 username/branch_name

#You should find the data previously created!