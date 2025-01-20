# Release Management

![image](https://github.com/user-attachments/assets/f90a3cde-d9e0-44ec-ace0-6f1dfc9c4fee)
### Checklist
- [X] 1.1
- [X] 1.2
- [X] 1.3
- [X] 1.4
- [X] 2.1
- [ ] 2.2
- [X] 2.3
- [X] 2.4
- [X] 2.5
- [X] 2.6
- [X] 2.7
- [X] 2.8
- [ ] 3.1+

## 1.1 The software is released to the end user.

Aan het einde van elke sprint zullen wij onze software via GitHub releasen aan de client.

Dit doen we door onze code die tegen die tijd op de “Developer” branch staat te testen en dan naar de “Release” branch te sturen.

## 1.2 Every release is based on well formatted user stories. 

Elke release willen we één of meerdere user stories gaan uitwerken, de lijst van alle user stories die we in de backlog hebben staat bij paragraaf 2.2.

Ons hoofd user story bepalen we tijdens de sprint planning en noteren deze in de notes:

![image](https://github.com/user-attachments/assets/daa8a192-7e53-45ae-803a-1fa6e4fec682)

## 1.3 A sprint planning is being held, and a sprint planning is made.

Aan het begin van elke sprint houden we een sprint planning waarbij we de balangrijkste taken noteren en het doel van de sprint. Dit doel gaat gecombineerd met een User Story die we uit willen werken.

Hierna kunnen we sub-taken uitschrijven en gaan verdelen, hiervoor gebruiken we git hub projects. In github Projects kan je namelijk issues aanmaken en deze koppelen aan pull requests. Deze issues kunnen we daarna opdelen in algemenen milestones. 
Op deze manier is het makkelijk bij te houden wanneer alle belangrijke taken van de sprints afgerond zijn.  

![image](https://github.com/user-attachments/assets/8cfe1ad1-c001-451d-9885-2f0d90b6e012)
![image](https://github.com/user-attachments/assets/0869b9ac-7193-43dd-a6af-35a885676d5c)


## 1.4 The new software is smoke tested. 

Voordat we de software naar de developer branch sturen op GitHub testen we de functionaliteit uiteraard, dit doen we vaak gewoon bij elkaar. Als iemand klaar is met zijn feature dan wordt een mede-student (binnen of buiten onze groep) gevraagd om het snel te testen, als er geen bugs zijn dan is het goed voor de rest van de app, als er nog wel bugs zijn dan moeten die eerst opgelost worden.

## 2.1 A feature release has been realized  (***).

Aan het eind van elke sprint leveren we onze coden op. Dit doen we door alle code die op de “development” branch staat te mergen op de release branch. Op deze branch testen we of alles werkt, en dat alle features die we nodig hebben voor de user story erin zitten.  Als dit allemaal goedgekeurd is dan sturen we de code door naar de ‘main’ branch.

## 2.2 An overview exist of all released user stories (and in which release).

Dit wordt wederom bij gehouden met github projects
. We kunnen alle user stories omzetten naar issues en die vervolgens linken aan een pull request.
Vervolgens zodra deze pull request is uitgevoerd wordt de issue op Done gezet. Op die manier kunnen we bijhouden welke user stories gereleased zijn en welke niet. 
![image](https://github.com/user-attachments/assets/64cd69ab-4b69-4403-828b-4ae16e4e97ff) 

## 2.3 The backlog contains all the items for a available development days per sprint * n sprints * m developers. (**)

In totaal zullen we 3 sprints hebben waarin we 5 werkdagen hebben met 6 developers. Dit geeft ons: 3 * 5 * 6 —> 15 * 6 = 90 User Stories.

Al deze user stories hebben we genoteerd in een excel sheet, een snapshot uit deze sheet is hieronder te zien.

![image](https://github.com/user-attachments/assets/dc0bc92c-e20d-4034-b734-ee125d335a0c)

![image](https://github.com/user-attachments/assets/4938ab4f-0c71-4800-ab4c-d26d3541b57e)

## 2.4 The new software is tested locally (system test)

In de pipeline zitten ook tests ingebouwd. Hierdoor kunnen we tests aan ons project toevoegen en deze worden dan automatisch getest zodra er een commit wordt gedaan op GitHub. Mocht het test resultaat negatief zijn dan krijg je een notificatie en kan de code niet gemerged worden, zodra de code is aangepast en de test slaagt dan kan pas de code gemerged worden.

![image](https://github.com/user-attachments/assets/6aa36bb4-14f8-4f47-858f-867ba68b3523)

## 2.5 A release has been rolled-back to an earlier stable version. (***)

Op het moment dat je een pull-request moet roll-backen (terugzetten naar een vorige versie) dan kan je op "revert" klikken, een nieuwe pull-request zal dan geopend worden waarin de wijzigingen van de 'orginele' pull-request ongedaan zullen worden gemaakt.

![image](https://github.com/user-attachments/assets/51cf5509-84b6-4932-8c88-2308b33ed14e)

De roll-back die wij hebben toegepast is [hier](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-1-greedy-goblins/pull/120) te vinden.


Mocht het nodig zijn dan hebben we een “hotfix” branch bedacht in ons branching model voor deze scenario.

## 2.6 A hotfix release has been realized (***) 

We hebben een hotfix uitgevoerd op een release. Er stond namelijk nog een nutteloze button in de release branch die verwijdert moest worden. 
![image](https://github.com/user-attachments/assets/059c9934-b838-4cc6-b5eb-45c0f9a08c10)


## 2.7 Project documentation is updated for every release (to support onboarding a new developer/tester)

Aan het eind van elke sprint willen we één dag inplannen om de documentatie te updaten. Hiervoor hebben we het volgende verschil tussen onze dfd van sprint 1 en onze laatste dfd van sprint 3 
![image](https://github.com/user-attachments/assets/15d1a7eb-2207-4203-8515-961f77a8f18c)
![image](https://github.com/user-attachments/assets/b2f006e5-ac1a-4c81-8740-74a9b814193b)




## 2.8 The new software is tested with the end user (acceptance test) 

Aan het eind van elke sprint hebben we minimaal 3 kandidaten genomen om te testen. Het testen verliep als volg. De test personen werden achter een laptop gezet met de app voor hen. De testers kregen daarna een paar simpele opdrachten zoals 'bestel bij een boer iets'. 
Terwijl deze opdrachten werden uitgevoerd observeerde dan een teamlid het gedrag van de tester en maakte notities. Aan het eind van alle opdrachten vroeg de observeerder daarna nog hoe de tester zijn of haar ervaring vond. De belangrijkste vindingen van deze testen zijn hierna opgeschreven. 
![image](https://github.com/user-attachments/assets/7611147f-0c81-4643-a476-207b45482fb2)


## 3.1 A (release schedule) planning is made for the long run, co-ordinated with the end user and developers.
In totaal zijn er drie release datum's, deze zijn bij de start van het project bepaald. Dit is steeds aan het einde van een "sprint".
Een sprint is bij ons twee weken (een totaal van 10 werkdagen), indien nodig kan je door dit systeem weer een nieuwe sprint toevoegen als dit nodig is.
1. ...
2. ...
3. 10 Januari
