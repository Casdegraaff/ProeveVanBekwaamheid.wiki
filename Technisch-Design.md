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

Als de speler een van de games kiest, speelt er een animatie af die inzoomt op de monitor. Zodra de animatie afgelopen is opend de game, dit zorgt ervoor dat de transitie van menu naar game erg vloeiend is voor de speler.

<img src="https://cdn.discordapp.com/attachments/744949183479283785/1108304972455616582/Animation.PNG" data-canonical-src="https://cdn.discordapp.com/attachments/744949183479283785/1108304972455616582/Animation.PNG" width="919" height="200" />

### Dialogue system

Met de dialogue system kan je op bepaalde momenten door een trigger van de speler een tekst pop-up tevoorschijn laten komen. De tekst die de speler te zien krijgt staat al vast, maar is wel veranderbaar. 

# Email game:

### Healthbar & game over

Elke keer als de speler een vraag fout beantwoordt gaat er een beetje health van de healthbar af. Als hij helemaal leeg is verliest de speler de game. Nu krijgt de speler een kans om de game opnieuw te proberen.

# Quiz game:

### Random vragen en score

De quiz game is bedoeld om meerdere keren te spelen. Als jij door de hele quiz heen bent gegaan kan je precies zien hoeveel punten je hebt gehaald. De speler wilt natuurlijk de max score halen, dus blijft spelen totdat alle vragen goed zijn beantwoord. Hierdoor hebben wij ervoor gekozen om de quiz vragen in een random volgorde te vragen elke keer als je het speelt. 
