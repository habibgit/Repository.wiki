From: https://explorers.myjetbrains.com/youtrack/issue/POC-22  
Author: Igor Erokhin  

Register for a free one year tier at http://aws.amazon.com/free/  
Check out http://aws.amazon.com/getting-started/  
        Things we need:  
         - aws account
         - IAM user, remember to download the credentials
- Add them to CircleCi AWS Credentials (In Project Settings -> AWS Credentials)
         - Add user policy ec2fullaccess
- Setup awscli locally for tesing, though you could get away with using it just on CircleCi
- Create EC2 instance
- Create Security Group, you can control if the machine is accessible from anywhere or just
from specific address range for specific port.
- Let CircleCi use the server to deploy the code.
this step is not automated, but it is similar to other IaaS providers since we setup a
Amazon Linux box and can use yum instead of apt-get.

Example repo:
https://github.com/interlinear/Repository
Builds at:
https://circleci.com/gh/interlinear/Repository/52

Caveats:
You still get billed for usage of the Free Tier, so be careful and set up alarms