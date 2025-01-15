# CI/CD Pipeline

Link naar de [notion](https://mmic.notion.site/Lesson-4-CI-CD-Pipeline-f38befed9a0640878cb9d12fae599b84)

![image3](https://github.com/user-attachments/assets/903225c6-8d9f-42ef-bf4d-0d1d64d8b409)
### Checklist
- [X] 1.1
- [X] 1.2
- [X] 2.1
- [X] 2.2
- [ ] 2.3
- [X] 2.4
- [ ] 3.1+

## 1.1 A suitable  development pipeline is chosen for the  application
Voor de Applicatie hebben wij gekozen om GithubActions te gebruiken omdat deze aangeraden werd door onze docenten. 

## 1.2 the build process is automatically  triggered on push.

![image4](https://github.com/user-attachments/assets/10a72b2d-9e89-43f0-b67b-704c6218584c)

Door het gebruik van on:push word de pipeline bij elke push geactiveerd. Dit geven wij ook door aan de gebruiker doormiddel van de eerste step van de Build-and-Test job

## 2.1 developers are informed when a build fails.

![image5](https://github.com/user-attachments/assets/188556e6-bacd-4e7b-b6a8-3f7937b176a6)

Deze job geeft door aan de gebruiker wanneer er iets fout is gegaan in de pipeline. 

## 2.2 the development pipeline produces working software.

![image6](https://github.com/user-attachments/assets/bfddac8d-1481-44c1-b8f1-b147596be1d6)

De pipeline installeert ook alle benodigde dependencies, en probeert alle code te builden. hierna voert hij tests uit om te garanderen dat de code werkt. 

## 2.3 the operation of the pipeline is made clear by means of a UML sequence diagram.

![image7](https://github.com/user-attachments/assets/d3130a6d-a193-4ea7-a5c1-2fb06c6b41c6)

## 2.4 (containerization is applied) de software code is packaged, tested, and deployed with all the required dependencies e.g. using Docker.

![image8](https://github.com/user-attachments/assets/93cf0add-b23a-42bd-90f7-9629ca74cc06)

Door middel van deze dockerfile wordt een container gemaakt die benodigdheden uitvoert en ook de code test. 

## 3.1 Environmental parameters are managed separately.

--

