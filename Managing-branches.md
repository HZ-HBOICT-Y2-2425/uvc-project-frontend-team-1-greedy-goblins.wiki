# Managing branches
Link naar de [notion](https://mmic.notion.site/Lesson-6-Managing-branches-d2d49fecbcc8425080318492aaa8798b)

![image](https://github.com/user-attachments/assets/f12c15ee-e3e0-4d4c-ad90-3e51d0031894)
### Checklist
- [X] 1.1
- [X] 2.1
- [X] 2.2
- [X] 2.3
- [X] 2.4
- [X] 3.1+

## 1.1 Pull-request are used to add new software to the main repository.
![image2](https://github.com/user-attachments/assets/dd382db6-55ac-4c6f-8c7c-e970b057b702)

De main repository maakt gebruik van de rulesets: Require a pull request before merging en Block force pushes.  
Het is daarom noodzakelijk dat iedereen de een merge-request goedkeurt voordat er gemerged kan worden.

## 2.1 A branching model exists that supports collaboration between team members.

De branching model waar we gebruik van maken (Hieronder uitgebeel) is een model waar meerdere features branches kunnen worden aangemaakt en in de development branch samen gemerged kunnen worden.
De development branch maakt gebruik van dezelfde ruleset als de main repository, waardoor de merge request altijd door een andere teamlid nagekeken moet worden.

![image](https://github.com/user-attachments/assets/23bf476a-73a5-4f1c-8f99-2bbd23b8594f)


## 2.2 The branching model supports multiple feature development.

Zoals beschreven in 2.1 support onze branching model gebruik van meerdere feature branches uitgetakt van de development branch. Deze kunnen hier ook weer gemakkelijk in gemerged worden door middel van een pull request, deze moet nog wel altijd worden nagekeken door een teamlid.

## 2.3 The branching model supports multiple releases. 

Elk release wordt gepushed van de Development-branch naar de Release-Branch. Alle release versies staan op de release branch.

## 2.4 The branching model supports a hotfix scenario (on released software).

Mocht er een hotfix nodig zijn ondersteund de branching model een hotfix-branch die naar de main/release-branch gemerged kan worden via een pull-request.

## 3.1 Other branching models / workflows are useful as well but did not fit the teams way of working (elaborate on the differences).

![image](https://github.com/user-attachments/assets/95524201-c39d-46d8-b341-b590f0acb60c)

Zoals boven aan te vinden gaat onze voorkeur naar de branching model: master, hotfix, releases, development en feature branches. De alternatieve branch model de “Three way” maakt alleen gebruik van: master, canidate en release. Dit maakt de branching model “schoner” alleen ons team ziet hier alleen het voordeel niet aan. Zoals beschreven in: https://www.rodhilton.com/2017/04/09/a-different-branching-strategy/ houdt het voornamelijk grote features in het project met een feature switch en voorkom je merge conflicts etc. Ons project groep werkt dicht op elkaar en code reviewen elkaar dagelijks waardoor het merge process vrij eenvoudig gaat. De feature switch is ook nog niemand echt mee bekent en met de werk “load” die wij hebben kiezen we voor de meest bekende keuzen. 