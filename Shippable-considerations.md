Shippable - the world's first containerized continuous integration platform.

Adriano Stewart:  
We did not use Shippable because when we managed pull, build automaticly and make a docker image, the docker image was 10.5GB+. Because Daniel and Kim managed to make things work in CircleCI we decided that there was not point using more time on Shippable.

Daniel Eriksson:  
- Function-wise Shippable is pretty much the same as CircleCI - seamless integration with Github, and built-in support for building Docker images. For deploying the images you still need to have a custom deploy routine pointing to some cloud server for both Shippable and CircleCI.

- When it comes Adriano's mentioned image size problem, I did not experience this.

- During my testing Shippable repeatedly reported that the build failed, and explicitly said that our Docker image was not pushed to the Docker hub, even though it was, and even though the entire build upon further inspection seemed to have run just fine

- The error messages can sometimes be somewhat obscure, i.e.:
[object Object] /home/shippable/build/build.sh: line 89: [object: command not found

- (Error messages in CircleCI are usually more concise)

- Sometimes doesn't discover that a Git push has been done, and therefore won't start a new build automatically