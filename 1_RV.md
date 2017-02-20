De relatieve vochtigheid en temperatuursensor is een component met 3 aansluitingen.

* 5V voeding
* Output
* Gnd

Doordat de sensor 2 grootheden meet maar slechts 1 output pin heeft worden de meetsignalen niet rechtstreeks doorgegeven naar de uitgang. De uitgang geeft de meetwaarden vrij onder de vorm van een pulssignaal. 

`_void start_test () {_`
  `_//Eerste puls laag_`
  `_digitalWrite (DigitalInput, LOW); // Geef de bus een laag signaal om data overdracht te starten_`
  `_delay (30); // Tijd wachten om de sensor de tijd te geven om te reageren_`
  `_//Vervolgens puls hoog_`
  `_digitalWrite (DigitalInput, HIGH);_`
  `_delayMicroseconds (40); // De sensor tijd geven om te reageren_`
  `_//Pinmode aanpassen naar input_`
  `_pinMode (DigitalInput, INPUT);_`
  `_//wachten op puls hoog_`
  `_while (digitalRead (DigitalInput) == HIGH);_`
  `_delayMicroseconds (80); // Wachten tot de bus een laag signaal geeft_`
  `_if (digitalRead (DigitalInput) == LOW);_`
  `_delayMicroseconds (80); // Na deze wachttijd klaar om data te verzenden_`
 
  `_for (int i = 0; i < 5; i ++) // De 5 bytes afvragen_`
    `_dataFrame[i] = read_data ();_`
 
  `_pinMode (DigitalInput, OUTPUT);_`
  `_digitalWrite (DigitalInput, HIGH); // De bus op true zetten, een laag signaal start opnieuw de transmissie van data_`
`_}_`
 
`_byte read_data () {_`
  `_byte data;_`
  `_for (int i = 0; i < 8; i ++) {_`
    `_if (digitalRead (DigitalInput) == LOW) {_`
      `_while (digitalRead (DigitalInput) == LOW); // wait for 50us_`
        `_delayMicroseconds (30); // determine the duration of the high level to determine the data is '0 'or '1'_`
      `_if (digitalRead (DigitalInput) == HIGH)_`
         `_data |= (1 << (7-i)); // De eerste bit moet helemaal links geplaatst worden dus 7 plaatsen doorschuiven naar links |= is een of bewerking op bit niveau_`
      `_while (digitalRead (DigitalInput) == HIGH); // data '1 ', wait for the next one receiver_`
     `_}_`
  `_}_`
`_return data;_`
`_}_`