IOT ( internet of things) is een verzamelnaam voor apparaten die op zelfstandige basis connectie maken met internet en automatisch data uitwisselen. Uiteraard is het ook voor ons project leuk als de gemeten data beschikbaar is via internet.  
Het meetinstrument wordt vaak binnen een beschermd netwerk opgesteld. Dit maakt het onmogelijk om rechtstreeks de data te bekijken voor gebruikers buiten het netwerk. Het zou niet veilig zijn mochten alle toestellen binnen een privé netwerk beschikbaar zijn voor het volledige internet. Hiervoor wordt een netwerk beveiligd door poorten af te sluiten.  
Om toch data beschikbaar te maken wordt op geregelde tijdstippen data weggeschreven naar een openbare server (pushen van data). De server is zo opgesteld dat deze wel beschikbaar is voor alle gebruikers.  

Om niet gebonden te zijn aan eigen servers/netwerken worden hiervoor open diensten gebruikt.  

http://dweet.io/ is een online dienst die het mogelijk maakt de data openbaar beschikbaar te stellen.
Het volstaat om `https://dweet.io/dweet/for/my-thing-name?hello=world` in een browser te plakken en op enter te duwen om data door te geven. My-thing-name is in dit geval de naam van het apparaat, hello is de naam van de variabele en world is de data. De naam van het apparaat moet uniek zijn anders wordt door verschillende toestellen maar één waarde geschreven.  
  
Plak je als test volgende regel in je browser `https://dweet.io/dweet/for/TestApp?data=20`  
Dan krijg je onderstaand als resultaat:  
`{"this":"succeeded","by":"dweeting","the":"dweet","with":{"thing":"TestApp","created":"2017-03-06T14:32:18.390Z","content":{"data":20},"transaction":"2c74b302-045c-4ee1-8f7c-3da789161bab"}}`  

De data is dan beschikbaar.  
  
Uiteraard is het ook leuk als de data op een aangename manier zichtbaar is. Dit wordt uitgevoerd door https://freeboard.io/
Op deze website maak je een login aan. Je creëert een nieuw dashboard en vervolgens krijg je de mogelijkheid de data van dweet.io zichtbaar te maken als tekst, grafiek of wijzerplaat. 