# Klant vereisten

De klant voor dit project is de gemeente van Amsterdam. Zij hebben aan ons gevraagd of wij een game willen maken die hun interne medewerkers de risico's van slechte cybersecurity laten zien. De game moet speelbaar zijn op pc. Voor het concept hebben wij creatieve vrijheid gekregen.

# Functioneel concept

Het concept die wij hebben bedacht voor de gemeente Amsterdam:

Wij hebben ervoor gekozen om 2 verschillende trainingen te maken die je kan spelen.

### Phising email game

In deze training ben je voor emails aan het checken in je outlook mailbox.
Het is jouw taak om goed de emails door te lezen en te zeggen of ze echt zijn of compleet nep.
Je mag zelf de volgorde kiezen waarin je de emails checkt.

### Cybersecurity trivia

in deze training beantwoordt je vragen over cybersecurity termen en situaties.
Voor elke goed beantwoordde vraag krijg je een punt voor je eindscore.



# functioneel deisgn

Het functioneel design kan worden opgesplitst in meerdere onderdelen:

### UI, Quinn:
* [Fake login scherm](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#fake-login-scherm)
* [Dialogue system](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#dialogue-system)

### Email game onderdelen, Quinn en Ruben:
* [Inbox](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#inbox)
* [Emails met real en fake buttons](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#emails-met-real-en-fake-buttons)
* [Healthbar](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#healthbar)

### Quiz game onderdelen, Cas:
* [Trivia vragen](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#trivia-vragen)
* [Score](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Functioneel-Ontwerp/#score)

# UI:

### Fake login Scherm, Quinn

Voordat je uberhaubt de kans krijgt om één van de trainingen te doen moet je eerst door deze login heen. De login pagina bestaat uit een gebruikersnaam en een wachtwoord. Ook is er een overslaan knop onderin het scherm. 

Als jij inlogt met ingevulde gegevens krijg je een melding. Deze melding vertelt je dat het niet altijd een goed idee is om zomaar je persoonlijke gegevens in te vullen. Hierna opent hij de main menu. Als jij op de overslaan knop drukt gebeurd er niks en ga je meteen naar de main menu.

### Dialogue system, Ruben

De dialogue system werkt als een pop-up tekstblok in beide trainingen. Voordat je aan de training kan beginnen geeft hij een kleine uitleg over de bedoeling van de game. Ook als je een fout maakt in je training komt hij tevoorschijn. Hij verteld je precies waarom je keuze fout was.

# Email game:

### Inbox, Ruben

In de phishing email game begin je met een volle Outlook mail inbox. Hierin heb je een hele lijst aan emails die jij moet gaan checken. Je kan ze aanklikken om te openen. De bedoeling is dat je door alle mails heen gaat.

### Emails met real en fake buttons, Quinn

In de emails heb je twee knoppen (1 voor echt, 1 voor nep) die je moet gebruiken om aan te geven of de mail echt of nep is. 

### Healthbar, Ruben

Om een beetje stress te geven aan de speler is er een healthbar in de game. Deze mechanic zorgt ervoor dat de speler goed de tijd neemt met het doorlezen van de emails en ze te keuren.

<br><br><br>

<img src="https://cdn.discordapp.com/attachments/744949183479283785/1108163393673756855/Algorithm_flowchart_example_1.0.png" data-canonical-src="https://cdn.discordapp.com/attachments/744949183479283785/1108163393673756855/Algorithm_flowchart_example_1.0.png" width="960" height="923" />

# Quiz game:

### Trivia vragen, Cas

In de quiz game heb je multiple choice vragen over verschillende soorten cybersecurity onderwerpen. 
Voorbeelden van de soort vragen zijn: 
* Wat betekend deze cybersecurity term? 
* Wat voor actie onderneem je in deze situatie? 

### Score, Cas

Voor elke goed beantwoorde vraag krijg je een punt. Aan het einde van de game krijg je een totale score gebasseerd op de max haalbare punten. Dit systeem zorgt ervoor dat je de game opnieuw kan spelen en je score kunt verbeteren.

<br><br><br>

<img src="https://cdn.discordapp.com/attachments/744949183479283785/1108161274866585670/Algorithm_flowchart_example_2.0.png" data-canonical-src="https://cdn.discordapp.com/attachments/744949183479283785/1108161274866585670/Algorithm_flowchart_example_2.0.png" width="959" height="999" />
