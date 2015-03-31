Adriano Stewart:  
Vi bruker ikke shippable fordi da vi først fikk til å pulle og bygge automatisk og i tillegg lage et docker image ble dette imaget 10.5GB+. Siden Daniel og Kim hadde funnet en løsning for Circle CI bestemte vi oss for at det ikke var noe grunn til å bruke mer tid på Shippable.

Daniel Eriksson:  
Function-wise Shippable is pretty much the same as CircleCI - seamless integration with Github, and built-in support for building Docker images. For deploying the images you still need to have a custom deploy routine pointing to some cloud server for both Shippable and CircleCI.