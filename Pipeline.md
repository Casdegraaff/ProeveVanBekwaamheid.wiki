# Trello (planning)
## User story conventions:
* Elke user story begint met: “Als speler," of “Als developer," etc.  
* Elke user story heeft To-do's die gelinked eraan staan (subtasks).  
* Elke user story heeft een label die de prioriteit aangeeft.
## Trello Workflow
* Userstories worden aangemaakt aan de hand van het concept.
* Op basis van de userstory worden er To-do's gemaakt.
* To-do's worden gelinkt aan een persoon.
* Als een To-do gedaan is wordt hij naar review/feedback/testing gezet.
* Na het checken wordt hij naar done gezet. 
# Github
* Als er aan een To-Do gewerkt gaat worden, wordt er een aparte branch voor aangemaakt.  
* Branches worden gemerged met de main branch als het voldoet aan de "[Definition of Done](https://github.com/Casdegraaff/ProeveVanBekwaamheid/wiki/Definition-of-Done)".  
* Elke sprint word er een versie gepushed vanaf de development branch naar de main branch, dus daar komen alleen volledige versies op.
* Elke feature branch wordt eerst gechecked door middel van een pull request voordat die in de development branch gemerged wordt, de pull request wordt altijd gedaan door een andere developer.
* aan het einde van elke sprint, wordt alles gepushed naar development. Daarna wordt er een release van gemaakt.
* Wanneer er een main versie gepushed wordt vanaf de development branch naar de main branch (einde van het project), worden de oude feature branches verwijderd.
# Art opleveren/implementeren
### De volledige [Art Pipeline document](https://docs.google.com/document/d/1UMBvgEr-7PVGkNEIOAwYO08P88UdJ7Fz6YbMjrq55bE/edit)
* Bij de implementatie van art wordt er een aparte branch voor aangemaakt.
* Als de artist de assets zelf kan implemten mag dat, anders helpt een van de developers mee.
* Zodra het in de game zit wordt het gepushed naar GitHub met een pull request.
* deze pull request wordt gemerged in de development branch.