I denne emnet har jeg lært meg hvordan jeg kan samarbeide på samme kode med en gruppe. Vi har jobbet mest med Lego Spike og har programmert på samme robot med mål om å oppnå prosjektet altså den siste oppgaven, oppgave 4. I denne oppgaven har jeg erfart meg med programmering og med å komme med forslag om hvordan vi som en gruppe vi kan forbedre koden. Jeg har lært meg bedre kommunikasjon og har fått mer erfaring innenfor programmering fra gruppemedlemmene mine. 

Vi er ikke ferdig med Oppgave 4 , men vi nærmer seg ferdig. Vi har bare noen utfordringer vi må komme oss gjennom. Her er koden for Oppgave 4:

[Opgv4.txt](https://github.com/user-attachments/files/33495429/Opgv4.txt)


Her er forklaring av koden:
Først så har vi en grenseverdi som er grensen til hva som er svart og hva som er hvit for sensoren. Inne i funksjonen som vi kjører med runloop har vi en while løkke som har en rekke følgene if-kommandoer: Før vi starter med if kommandoene så har vi 2 variabler som er kobla til fargesensorene, de skal få en verdi fra 0 til 100 basert på refleksjonen den måler, altså refleksjonen går mot 0 når den ser mørk farge og mot 100 når den går mot hvit. Da kommer if kommandoene. Den første if kommandoene sjekker om begge av sensorene er over grensa, altså når de ser hvit, da kjører bilen rett frem. Neste så er det en elif setning som sjekker om begge av sensorene er svart, da kjører bilen rett fram og ignorerer andre kommandoer, denne fungerer ikke ordentlig og er hoved utfordringen for oss. De 2 neste el-if setningene sjekker om en eller den andre sensoren er under grensen, da vil bilen snu til den tilsvarene retningen.
