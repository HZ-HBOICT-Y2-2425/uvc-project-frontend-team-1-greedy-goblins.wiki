# CI/CD Pipeline

Link naar de [notion](https://mmic.notion.site/Lesson-4-CI-CD-Pipeline-f38befed9a0640878cb9d12fae599b84)

![image3](https://github.com/user-attachments/assets/903225c6-8d9f-42ef-bf4d-0d1d64d8b409)
### Checklist
- [X] 1.1
- [X] 1.2
- [X] 2.1
- [X] 2.2
- [X] 2.3
- [X] 2.4
- [ ] 3.1+

## 1.1 A suitable  development pipeline is chosen for the  application
Voor de Applicatie hebben wij gekozen om GithubActions te gebruiken omdat deze aangeraden werd door onze docenten. 
<details>
<summary>Klik hier om de pipeline .github.workflow te zien</summary>

```
name: GitHub Actions Demo
run-name: ${{ github.actor }} is testing out GitHub Actions 🚀

on: [push]

jobs:
  Build-and-Test:
    runs-on: ubuntu-latest
    steps:
      # Toon dat de job is getriggerd door een push
      
run: echo "🎉 The job was automatically triggered by a ${{ github.event_name }} event."

      # Check out the repository
      
name: Check out repository code
      uses: actions/checkout@v4

      # Lijst de repository-bestanden op voor inspectie
      
name: List repository files
      run: ls -R

      # Installeer Node.js en npm
      
name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: "18.x"
        cache: "npm"

      # Install dependencies
      
name: Install Dependencies
      run: |
        echo "Installing dependencies..."
        npm ci
        echo "Dependencies installed."

      # Run production build
      
name: Run Production Build
      run: |
        echo "Running production build..."
        npm run build

      # Test-stap
      
name: Run Tests
      run: |
        echo "Running tests..."
        node --experimental-vm-modules node_modules/jest/bin/jest.js
        echo "All tests passed!"

      # Lint-stap
      
name: Run Linter (ESLint)
      run: |
        echo "Running ESLint..."
        npm run lint --ext || exit 1
        echo "ESLint finished!"

  Notify-Failure:
    needs: Build-and-Test
    if: failure()
    runs-on: ubuntu-latest
    steps:
      
run: echo "❌ Build failed! Notifying developers..."
```
</details>

## 1.2 the build process is automatically  triggered on push.

![image4](https://github.com/user-attachments/assets/10a72b2d-9e89-43f0-b67b-704c6218584c)

Door het gebruik van on:push word de pipeline bij elke push geactiveerd. Dit geven wij ook door aan de gebruiker doormiddel van de eerste step van de Build-and-Test job

## 2.1 developers are informed when a build fails.

![image5](https://github.com/user-attachments/assets/188556e6-bacd-4e7b-b6a8-3f7937b176a6)

Deze job geeft door aan de gebruiker wanneer er iets fout is gegaan in de pipeline. 

Daarnaast maken we gebruik van een bot in onze Discord server, een snippet van wat deze bot deelt staat hieronder:
![image](https://github.com/user-attachments/assets/1dc8c8c8-0e2f-4f0f-8cf3-67b0701a71f3)


## 2.2 the development pipeline produces working software.

![image6](https://github.com/user-attachments/assets/bfddac8d-1481-44c1-b8f1-b147596be1d6)

De pipeline installeert ook alle benodigde dependencies, en probeert alle code te builden. hierna voert hij tests uit om te garanderen dat de code werkt.
Er kan enkel een pul request gesloten worden zodra er geen error's zijn in de pipeline.
Mocht er wel een error zijn dan zie je het volgende:
![image](https://github.com/user-attachments/assets/822bf4da-f686-4716-9749-ed0a292479bf)
 

## 2.3 the operation of the pipeline is made clear by means of a UML sequence diagram.

![image](https://github.com/user-attachments/assets/4e9429f6-25c0-4ca4-b3f7-30497a223c52)

## 2.4 (containerization is applied) de software code is packaged, tested, and deployed with all the required dependencies e.g. using Docker.

![image8](https://github.com/user-attachments/assets/93cf0add-b23a-42bd-90f7-9629ca74cc06)

![image](https://github.com/user-attachments/assets/3a15361d-3d31-41a4-865e-6eded12dd532)


Door middel van deze dockerfile en  docker compose file wordt een container gemaakt die ervoor zorgt dat containerization wordt uitgevoerd zodra je docker compose up doet. Dit wordt ook getest bij elke push in een tweede pipeline.

<details>
<summary>Klik hier om de code van de Docker Compose Workflow te zien</summary>

```
name: Docker Compose Workflow

on: [push]

jobs:
  build-and-run:
    runs-on: ubuntu-latest

    steps:
      
name: Checkout code
      uses: actions/checkout@v4

      
name: Install Docker Compose
      run: |
        sudo apt-get update
        sudo apt-get install -y docker-compose

      
name: Start Application with Docker Compose
      run: |
        docker-compose up --build -d

      
name: Verify Running Services
      run: |
        docker-compose ps
```
</details>

## 3.1 Environmental parameters are managed separately.

--

