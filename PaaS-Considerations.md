     Paas considered:

    elastx.com which is jelastic:
        pros
            does not require credit card to start using
            easy setup
        cons
            did not manage to set up ssh access
            how do we automate the tasks of setting up the servers?
            we can click with a mouse, but no scripting is available
    OpenShift Online:
        pros
            cli tools
            scriptable
        cons
            need to install the tools
    anynines.com:
        pros
            cli interface
        cons






Consider the following tutorial:
https://developers.openshift.com/en/getting-started-windows.html

After running
rhc setup
you can setup jenkins on Openshift
go for
rhc app create <app name> jenkins-1
Store output somewhere for future reference.
Setup Jenkins as you usually would.
Mark that git plugin is already installed.

Rationale:
On OpenShift we would be able to script the configuration and automate the setup.
There is a web console avalaible as on Elastx.com but is seems a little bit more
consistent, though I did not find Docker containers there yet. 