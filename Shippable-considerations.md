Adriano Stewart:  
We did not use Shippable because when we managed pull, build automaticly and make a docker image, the docker image was 10.5GB+. Because Daniel and Kim managed to make things work in CircleCI we decided that there was not point using more time on Shippable.

Daniel Eriksson:  
Function-wise Shippable is pretty much the same as CircleCI - seamless integration with Github, and built-in support for building Docker images. For deploying the images you still need to have a custom deploy routine pointing to some cloud server for both Shippable and CircleCI.