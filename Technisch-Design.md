# Intro

Wij hebben ervoor gekozen om alle gameplay mechanics heel erg simpel in design te houden. Ook zijn ze zo geschreven dat een andere developer er makkelijk aan door zou kunnen werken.

# Technisch design

Het technisch design kan worden opgesplitst in meerdere onderdelen:

### UI:
* [Monitor animaties](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Technisch-Ontwerp/#monitor-animaties)
* [Dialogue system](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Technisch-Ontwerp/#dialogue-system)

### Email game onderdelen:
* [Healthbar](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Technisch-Ontwerp/#healthbar)

### Quiz game onderdelen:
* [Random vragen](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Technisch-Ontwerp/#random-vragen)

# UI:

### Monitor animaties

**Hover:**

Als de speler met de muis over een van de monitoren gaat veranderd hij van kleur en komt er een tekst boven te staan met de naam van de game.
Dit geeft de speler wat meer informatie over de keuze die hij gaat maken.

**Games:**

Als de speler een van de games kiest, speelt er een animatie af die inzoomt op de monitor. Zodra de animatie afgelopen is opent de game, dit zorgt ervoor dat de transitie van menu naar game erg vloeiend is voor de speler.

<img src="https://cdn.discordapp.com/attachments/744949183479283785/1108304972455616582/Animation.PNG" data-canonical-src="https://cdn.discordapp.com/attachments/744949183479283785/1108304972455616582/Animation.PNG" width="919" height="200" />

### Dialogue system

Met de dialogue system kan je op een bepaalde trigger, zoals knoppen en collisions, een NPC-script neerzetten. Je kunt in de inspector waar de NPC-script is geplaatst de naam en dialoog toevoegen, daarna als de trigger is geactiveerd komt er een textbox tevoorschijn met de naam en dialoog die is toegevoegd in de inspector.

<img src="https://media.discordapp.net/attachments/889445941717897246/1108316409857056879/image.png" />
 <img src="https://media.discordapp.net/attachments/889445941717897246/1108322333736841278/image.png" width="550" height"450" />

# Email game:

### Healthbar & game over

Elke keer als de speler een vraag fout beantwoordt gaat er een beetje health van de healthbar af. Als hij helemaal leeg is verliest de speler de game. Nu krijgt de speler een kans om de game opnieuw te proberen.

![Healtbar2 0](https://github.com/Casdegraaff/ProeveVanBekwaamheid/assets/54802902/5779c07d-1b15-40e9-8e9d-a87b8a450800)
![LoseScreen](https://github.com/Casdegraaff/ProeveVanBekwaamheid/assets/54802902/565d1312-ce10-407a-8c79-516e65fe8d7a)

# Quiz game:
### Random vragen en score

De quiz game is bedoeld om meerdere keren te spelen. Als jij door de hele quiz heen bent gegaan kan je precies zien hoeveel punten je hebt gehaald. De speler wilt natuurlijk de max score halen, dus blijft spelen totdat alle vragen goed zijn beantwoord. Hierdoor hebben wij ervoor gekozen om de quiz vragen in een random volgorde te vragen elke keer als je het speelt.

![Score](https://github.com/Casdegraaff/ProeveVanBekwaamheid/assets/54802902/3d40b117-05a2-4657-877a-1e06fd3eb354)
