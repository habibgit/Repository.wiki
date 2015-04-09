Elastx is a Platform as a Service (PaaS) hosting provider.

1: Register at www.elastx.com

2: Log in

3: Navigate to / make sure you are at the Jelastic administration panel (https://app.jelastic.elastx.net/)

4: Choose "Marketplace" (don't press the little arrow to the right)

5: In the list that appears, hover Jenkins and press "Install"

6: Choose an adequate environment name (this will be the address to the server)

7: Press "Install"

8: Now wait ...

9: When Jenkins has successfully been deployed, press "Open in browser"

10: Wait for Jenkins to get ready to work

11: Press "Configure Jenkins" (the tool icon)

12: Press "Manage Plugins" (the puzzle piece icon)

13: Press "Available"

14: Use your browser's text search feature (Ctrl + F) and search for:
This plugin integrates Jenkins with Github projects.

15: Hopefully you found the GitHub Plugin. Mark/check this one, and press "Download now and install after restart"

16: Mark/check that Jenkins should restart after installation (at the bottom)

17: Wait ... This will take a minute or two

18: Press F5 as fast as you can until Jenkins is back up

19: Press "Configure Jenkins"

20: Press "Manage system"

21: Scroll down, and press "Delete Git"

22: Press "Add Git"

23: Choose "Jgit"

24: Press "Save"

25: Press "New Item"

26: Choose an item name and "Build a free-style software project"

27: Press "OK"

28: Under "Source Code Management" choose "Git"

29: Input an adequate repository URL

30: Next to "Credentials" press "Add"

31: For "Kind", choose "Username with password"

32: Input username and password for a valid github account

33: Press "Add"

34: Press "Save"

35: Press "Build now"

36: Under "Build History", press the line that appears

37: Press "Console output"

38: Interpret the output and determine if your clone was successful. Hopefully it was.