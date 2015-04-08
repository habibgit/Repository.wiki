#Feedback on How To document on Github
##General comments
The how to is missing instructions on how to check if everything is working.
It is also missing a technology overview. Something like:
Github – used for version control and storage of source code.
Circle - …
Docker - …
Docker needs sudo to run. Can this be avoided?
##Part I
###Setting up GitHub
We should use private repos to avoid exposing internal workings of the application, credentials and company name.
###Creating the project
There is a lot of unnecessary configuration here, like “delete this” and “edit this”. Should be as simple as “fork this project”.
###Creating a circle.yml file
If we extract Docker path, email and username from this file, like we already do with password, we can omit this step.
There is a formatting error in the circle script: under “dependencies” remove “override” and backward indent next four lines.
###Setting up Circle Ci
Add Docker path, email and username as environment variable here.
We should investigate if we could limit Circle Ci access to Docker. Like a create/read account. As of now Circle has full access to the Docker account.
##Part II
###Setting up the Ubuntu server
We should find an alternative to services that require credit cards for trails.
###Installing Docker on the server
If this is on a server that uses APT, like Ubuntu, we don’t need wget, just “sudo apt-get install docker.io”.
###Setting up the Circle CI
Specify which file one needs to edit. Preferably this should be preconfigured.
Why do Circle CI need full access to the git repository? If this is related to deploy, use the “Deploy keys” option instead.