De relatieve vochtigheid en temperatuursensor is een component met 3 aansluitingen. (DHT11) [datasheet](http://www.micropik.com/PDF/dht11.pdf)

* 5V voeding
* Output
* Gnd

Doordat de sensor 2 grootheden meet maar slechts 1 output pin heeft worden de meetsignalen niet rechtstreeks doorgegeven naar de uitgang. De uitgang geeft de meetwaarden vrij onder de vorm van een pulssignaal. De info hiervan vind je terug in de datasheet. 

Onderaan deze pagina staat de code voor het uitlezen van het pulssignaal van de sensor. Het concept van arduino is gebouwd op het gebruik van bibliotheken. Onderstaande code kan dus ook onder de vorm van een bibliotheek toegevoegd worden aan het project. Bekijk de pagina bibliotheken om te zien welke bibliotheken gebruikt zijn.

`void start_test () {`  
  `//Eerste puls laag`  
  `digitalWrite (DigitalInput, LOW); // Geef de bus een laag signaal om data overdracht te starten`  
  `delay (30); // Tijd wachten om de sensor de tijd te geven om te reageren`  
  `//Vervolgens puls hoog`  
  `digitalWrite (DigitalInput, HIGH);`  
  `delayMicroseconds (40); // De sensor tijd geven om te reageren`  
  `//Pinmode aanpassen naar input`  
  `pinMode (DigitalInput, INPUT);`  
  `//wachten op puls hoog`  
  `while (digitalRead (DigitalInput) == HIGH);`  
  `delayMicroseconds (80); // Wachten tot de bus een laag signaal geeft`  
  `if (digitalRead (DigitalInput) == LOW);`  
  `delayMicroseconds (80); // Na deze wachttijd klaar om data te verzenden`  
   
  `for (int i = 0; i < 5; i ++) // De 5 bytes afvragen`  
    `dataFrame[i] = read_data ();`  
 
  `pinMode (DigitalInput, OUTPUT);`  
  `digitalWrite (DigitalInput, HIGH); // De bus op true zetten, een laag signaal start opnieuw de transmissie van data`
`}`  
   
`byte read_data () {`  
  `byte data;`  
  `for (int i = 0; i < 8; i ++) {`  
    `if (digitalRead (DigitalInput) == LOW) {`  
      `while (digitalRead (DigitalInput) == LOW); // wait for 50us`  
        `delayMicroseconds (30); // determine the duration of the high level to determine the data is '0 'or '1'`  
      `if (digitalRead (DigitalInput) == HIGH)`  
         `data |= (1 << (7-i)); // De eerste bit moet helemaal links geplaatst worden dus 7 plaatsen doorschuiven naar links |= is een of bewerking op bit niveau`  
      `while (digitalRead (DigitalInput) == HIGH); // data '1 ', wait for the next one receiver`  
     `}`  
  `}`  
`return data;`  
`}`  