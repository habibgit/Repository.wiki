Microsoft Azure is an open, flexible, enterprise-grade cloud computing platform

1: Make a user on the Microsoft Azure site.

2: If you get a site with gray background, click on your username and then "switch to new portal".

3: Click on marketplace.

4: Search for docker.

5: Click on "docker on ubuntu server"

6: Click create.

7: Choose name etc. In the bottom of the list you will find location, pick something that is close.

8: Wait.

9: Wait.

10: Wait.

11: Click on the newly made server.

12: Click on settings.

13: Click on properties.

14: Copy the content of the ssh field.

15: Open your preferred ssh agent and connect it to the copied link.

16: Run docker commands.

17: Go back to the Azure site and click on your server.

18: Click on settings.

19: Click on endpoints.

20: Click on the plus sign to make a new endpoint.

21: Give it a name. Public port is the one you connect to. Private port is the one that is known inside the server (ref. docker run -p port:port.....)

22: Click ok.

23: Repeat step 20-22 for all ports you want to be visible. (You have to wait until Azure is done with one port before you can do it again).

24: Go to your website (same as ssh link without port number 22. Remember the port number you added in step 20-22)