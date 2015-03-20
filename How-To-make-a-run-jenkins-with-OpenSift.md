1) Navigate to https://www.openshift.com/ and sign up.

2)When you click on the "start a new project" you will go through 3 steps
  a)choose type of application: click on Jenkins server
  b)configure the application: just choose a proper url on the public url box and the click on "create application"      on the bottom.
  c) click on the application and it will take you to the jenkins page.

4)On you jenkins page :
 a) Choose an item name and "Build a free-style software project"
 b) Press "OK"
 c) Under "Source Code Management" choose "Git"
 d) Input an adequate repository URL

 f) navigate to you configure in your application
 g)under "source code managment"choose git and type in the github URL.
 h)mark the poll SCM radiobutton under build trigger
 i)under build, choose Maven version:maven and Goals: clean verify
 j)click on the advanced button and then type in the path to the pom.xml file in your project

 4.1)Navigat to manage jenkins:
     a)In the "# of executors"-field tast 2.
     b)Under Maven configuraion choose :"Default settings provider:Use default maven settings " and "Default global settings provider:Use default maven global settings"
     c)Under Git fill in: "Name:Default" and "path to git executable : git"





 35) Press "Build now"
 36) Under "Build History", press the line that appears
 37) Press "Console output"
 38) Interpret the output and determine if your clone was successful. Hopefully it was.



  



