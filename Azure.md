Steg 1: Opprett bruker på microsoft azure sin side. (google it!)
Step 1: Make a user on the microsoft azure site.

Steg 2: Hvis du kommer til en side med grå bakgrunn, trykk på brukernavnet ditt og så "switch to new portal".
Step 2: If you get a gray background, click on your username and then "switch  to new portal".

Steg 3: Trykk på marketplace
Step 3: Click on marketplace.

Steg 4: Søk etter docker
Steg 4: Search for docker.

Steg 5: Trykk på "docker on ubuntu server"
Step 5: Click on "docker on ubuntu server"

Steg 6: Trykk create
Step 6: Click create.

Steg 7: Velg navn osv. Nederst i lista finner du også lokasjon. Ta noe i nærheten!
Step 7: Choose name etc. In the bottom of the list you will find location, pick something that is close.

Steg 8: Vent.
Step 8: Wait.

Steg 9: Vent.
Step 9: Wait.

Steg 10: Vent
Step 10: Wait.

Steg 11: Trykk på den nylig opprettede serveren
Step 11: Click on the newly made server.

Steg 12: Trykk på settings
Step 12: Click on settings.

Steg 13: Trykk på properties
Step 13: Click on properties.

Steg 14: Kopier innholdet i ssh feltet.
Step 14: Copy the content of the ssh field.

Steg 15: Åpne din prefererte ssh agent og koble til med den nylig kopierte linken.
Step 15: Open your preferred ssh agent and connect it to the copied link.

Steg 16: Kjør docker kommandoer.
Step 16: Run docker commands.

Steg 17: Gå tilbake til Azure siden og trykk på serveren din.
Step 17: Go back to the Azure site and click on your server.

Steg 18: Trykk på settigns
Step 18: Click on settings.

Steg 19: Trykk på endpoints
Step 19: Click on endpoints.

Steg 20: Trykk på pluss tegnet for å lage en ny endpoint.
Step 20: Click on the plus sign to make a new endpoint.

Steg 21: Gi den et navn. Public port = den du kobler deg til. Private port = den som er kjent inne i serveren (ref. docker run -p port:port.....)

Step21: Give it a name. Public port is the one you connect to. Private port is the one that is known inside the server (ref. docker run -p port:port.....)

Steg 22: Trykk ok.
Steg 22: Click ok.

Steg 23: repiter 20-22 for alle porter du vil skal være synlige. (Må vente til Azure er ferdig med å lage en før du kan gjøre det igjen)

Step 23: Repeat step 20-22 for all ports you want to be visible. (You have to wait until Azure is done with one port before you can do it again).

Steg 24: Gå til nettsiden din (samme som ssh link uten portnummer 22. Husk portnummer som du la til i steg 20-22!)

Step 24: Go to you website (same as ssh link without port number 22. Remember the port number you added in step 20-22)