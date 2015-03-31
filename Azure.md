Steg 1: Opprett bruker på microsoft azure sin side. (google it!)

Steg 2: Hvis du kommer til en side med grå bakgrunn, trykk på brukernavnet ditt og så "switch to new portal".

Steg 3: Trykk på marketplace

Steg 4: Søk etter docker

Steg 5: Trykk på "docker on ubuntu server"

Steg 6: Trykk create

Steg 7: Velg navn osv. Nederst i lista finner du også lokasjon. Ta noe i nærheten!

Steg 8: Vent.

Steg 9: Vent.

Steg 10: Vent

Steg 11: Trykk på den nylig opprettede serveren

Steg 12: Trykk på settings

Steg 13: Trykk på properties

Steg 14: Kopier innholdet i ssh feltet.

Steg 15: Åpne din prefererte ssh agent og koble til med den nylig kopierte linken.

Steg 16: Kjør docker kommandoer.

Steg 17: Gå tilbake til Azure siden og trykk på serveren din.

Steg 18: Trykk på settigns

Steg 19: Trykk på endpoints

Steg 20: Trykk på pluss tegnet for å lage en ny endpoint.

Steg 21: Gi den et navn. Public port = den du kobler deg til. Private port = den som er kjent inne i serveren (ref. docker run -p port:port.....)

Steg 22: Trykk ok.

Steg 23: repiter 20-22 for alle porter du vil skal være synlige. (Må vente til Azure er ferdig med å lage en før du kan gjøre det igjen)

Steg 24: Gå til nettsiden din (samme som ssh link uten portnummer 22. Husk portnummer som du la til i steg 20-22!)