Step 1: Make a user on the microsoft azure site.

Step 2: If you get a site with gray background, click on your username and then "switch to new portal".

Step 3: Click on marketplace.

Steg 4: Search for docker.

Step 5: Click on "docker on ubuntu server"

Step 6: Click create.

Step 7: Choose name etc. In the bottom of the list you will find location, pick something that is close.

Step 8: Wait.

Step 9: Wait.

Step 10: Wait.

Step 11: Click on the newly made server.

Step 12: Click on settings.

Step 13: Click on properties.

Step 14: Copy the content of the ssh field.

Step 15: Open your preferred ssh agent and connect it to the copied link.

Step 16: Run docker commands.

Step 17: Go back to the Azure site and click on your server.

Step 18: Click on settings.

Step 19: Click on endpoints.

Step 20: Click on the plus sign to make a new endpoint.

Step21: Give it a name. Public port is the one you connect to. Private port is the one that is known inside the server (ref. docker run -p port:port.....)

Steg 22: Click ok.

Step 23: Repeat step 20-22 for all ports you want to be visible. (You have to wait until Azure is done with one port before you can do it again).

Step 24: Go to your website (same as ssh link without port number 22. Remember the port number you added in step 20-22)