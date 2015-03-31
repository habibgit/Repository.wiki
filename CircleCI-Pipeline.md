How to get CircleCI to:

    automatically pull after a git push
    build a docker image based on contents of the git repo
    push the docker image to the cloud

:

(Attachments can be found here: https://explorers.myjetbrains.com/youtrack/issue/POC-16)

01) Go to https://circleci.com/ - register/log in/federate

02) You need a file named cicle.yml in your git repo - IT MUST BE IN THE ROOT DIRECTORY. Just use the attached file for now, but edit the docker push line so it matches your own repo.

03) This file points to a Dockerfile (also in the root directory). You can use your own Dockerfile, or the attached one (the attached one requires an index.html in the root directory)

04) cicle.yml contains an environment variable for the docker password. Configure your own password under CircleCI Project Settings > Environment Variables. Name it DOCKER_PASS (so it matches the name in the Dockerfile).

05) Git push

06) Get ready to be amazed

07) Go to https://circleci.com/ and find your connected repo

08) Be amazed

For verification you can pull the newly pushed image and boot it up locally through docker.