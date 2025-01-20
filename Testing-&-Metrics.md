# Testing & Metrics

Link naar de [notion](https://mmic.notion.site/Lesson-5-Testing-Metrics-30c90c8199e94259a333fd5df8ff5d85)

![image9](https://github.com/user-attachments/assets/1b0aa384-3212-49de-9b39-d1885a924293)
### Checklist
- [X] 1.1
- [X] 2.1
- [X] 2.2
- [X] 2.3
- [ ] 3.1+

## 1.1 Unit tests are executed locally inside the IDE.
<details>
<summary>calculateCo2Emissions.test (Frontend)</summary>

```
import { calculateCo2Emissions } from "../src/lib/calculators/co2Calculator.mjs";  // adjust if the path is different

describe("calculateCo2Emissions", () => {
  it("should calculate CO2 emissions correctly", () => {
    const productFactor = 2.5;
    const distance = 100; // km
    const transportFactor = 0.15;

    const result = calculateCo2Emissions(productFactor, distance, transportFactor);
    expect(result).toBe(37);  // Math.floor(100 * 2.5 * 0.15) = 37
  });

  it("should return 0 emissions when all parameters are zero", () => {
    const result = calculateCo2Emissions(0, 0, 0);
    expect(result).toBe(0);
  });

  it("should calculate with a large number (edge case)", () => {
    const productFactor = 3;
    const distance = 1000;  // km
    const transportFactor = 0.5;

    const result = calculateCo2Emissions(productFactor, distance, transportFactor);
    expect(result).toBe(1500); // Math.floor(1000 * 3 * 0.5) = 1500
  });
});
```
</details> 
<details>
<summary>calculateORSRoute.test (Frontend)</summary>
```
```
</details> 
<details>
<summary>productEmissionCalculator.test (Frontend)</summary>
```
```
</details> 
<details>
<summary>categoryController.test (Backend)</summary>
```
```
</details> 

Op het moment dat je in de console ‘npm run test’ typt, worden alle .test files getest, op dit moment is dat maar één file die kijkt of 1 + 2 gelijk is aan 3, maar dit zal in de loop van het project uitgebreid worden. 

Dit werkt doordat in de package.json file door npm jest wordt geinstalleerd en gebonden aan deze functie. Jest is een framework dat javascript bestanden test, in onze applicatie hebben we bijvoorbeeld een bestand genaamd sum.js waar een simpele additie functie in staat:

![image10](https://github.com/user-attachments/assets/23a539f2-460c-4fdf-ad4a-cbfed2c2c9e5)

In een file genaamd sum.test.js wordt voor deze functie getest:

![image11](https://github.com/user-attachments/assets/dfd88f8f-c35f-4e48-b937-4a4431dc1b44)

en op het moment dat dit getest wordt met npm run test, krijgen we dit:

![image12](https://github.com/user-attachments/assets/1f290c3d-6daa-49cc-bbfd-8750c614496a)

wat aangeeft dat alle tests geslaagd zijn.

## 2.1 unit tests are automatically executed inside the development pipeline.

Op het moment dat er iets naar git gepushed wordt, moet dat eerst door de pipeline, waar de applicatie gebouwd wordt. In het .yaml bestand waar de pipeline in staat hebben we een command toegevoegd die automatisch bij elke push de tests uitvoert. (voor meer uitleg hierover zie [CI/CD Pipeline](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-1-greedy-goblins/wiki/CI-CD-Pipeline)):

![image](https://github.com/user-attachments/assets/baae74b7-0f75-45b2-bcfb-83fd2769b9c4)

En op het moment dat er iets naar github gepushed wordt onder het kopje actions in de stap build-and-test een test gerund:

![image](https://github.com/user-attachments/assets/11192965-dfef-4fb3-ab06-f09a8a0426c8)

Op het moment dat er iets fout gaat met deze tests krijgen we deze melding terug:

![image](https://github.com/user-attachments/assets/08bc79de-eee0-4e06-8a9f-407e8d1478fd)
![image](https://github.com/user-attachments/assets/d6044505-f5df-4a48-9c1b-aabdc7f0284b)

Dit zorgt er ook voor dat je deze versie van een branch niet naar de main, en in ons geval ook development, branch kan pushen.

## 2.2 a linter is added to the pipeline and adjusted in accordance to the teams coding standards.

Wij hebben ervoor gekozen om aan ons project eslint als linter toe te voegen, dit is een open source project dat je helpt met het vinden van codeer fouten in je .js bestanden. Dit is hoe een standaard document eruit ziet:

![image](https://github.com/user-attachments/assets/d8581ce1-1ef5-4cbe-a8f7-2ffe80805b5f)

Dit is zeer gemakkelijk in een project waar je alleen maar werkt in .js bestanden, dit is namelijk zo in de backend, maar in de frontend werken we vooral met svelte. In eerdere versies was het mogelijk om dit soort andere bestanden te —extracten, maar sinds versie 9.0.0 is dat niet meer mogelijk, dus hebben we op een andere manier ze samen moeten laten werken. Namelijk door een plugin genaamd eslint-plugin-svelte, deze plugin heeft zijn eigen regels die alleen gelden voor svelte bestanden, maar alle eslint regels gelden hier ook voor, na een paar toegevoegde regels ziet het eslint.config.js bestand er zo uit:

![image](https://github.com/user-attachments/assets/66609307-0b8c-4d44-902d-1de445be6ff2)

En op het moment dat we de zelf gemaakt command ‘npm run lint’ gebruiken krijgen we dit

![image](https://github.com/user-attachments/assets/6e447147-29b3-45e7-90a7-337781870860)

Er zijn dus 7 problemen, waarvan ze allemaal een warning zijn, in het eindproduct zullen deze warnings aangepast worden naar errors terrug verandert na verder overleg met ons team over wat wij wel en niet willen. Dit is ook aan onze pipeline toegevoegd en op het moment dat er iets naar git gepushed wordt checkt github actions alle code op fouten:

![image](https://github.com/user-attachments/assets/0033e5c6-06a4-4cc7-9205-ee6b88b59332)

Dit is wat actions terug geeft op het moment dat we pushen, precies hetzelfde als bij de command en op het momment dat er een error is krijgen we dit:

![image](https://github.com/user-attachments/assets/a2e3a188-3991-45ee-868b-ee05c179819a)
![image](https://github.com/user-attachments/assets/14d6a671-b11d-45ff-8d86-47828b450de6)

Dit betekent dat op het moment dat er iets fout is met je code, je hem niet kan mergen met main.

## 2.3 an advanced static code analysis tool is run by the CI pipeline reporting code metrics such as: code smells and cyclomatic complexity, code coverage.

De code smells en cyclomatic complexity worden berekent en aangegeven in onze linter wanneer je npm run lint runt en de code coverage wordt berekent en getoond in onze unit tests wanneer je node --experimental-vm-modules node_modules/jest/bin/jest.js runt (npm run test werkt niet meer door imports/extends).

De code smells zijn alle parameters die worden aangegeven met eslint en de svelte plugin daarvoor, een voorbeeld hiervan is console.log die niet nodig zijn voor de code en functies die niet gebruikt worden. Omdat we de code wel willen releasen voor elke sprint zijn deze code smells op warnings gezet, maar voor de CIN opdracht zullen we de ergste op errors zetten en deze oplossen.

![image](https://github.com/user-attachments/assets/54025bab-d847-45d4-a35f-fa1e0d024070)

De Cyclomatic complexity (het aantal verschillende paden dat een functie kan nemen, alle if statements en or/and statements) wordt berekent met een plugin genaamd "eslint-plugin-visual-complexity", deze staat nu op een maximum van 6, dat betekent dat op het moment dat een functie meer dan 6 mogelijke paden heeft je een error krijgt. Als een functie echt een grotere complexiteit nodig heeft kunnen we deze functie buiten de linter sluiten, maar zorg wel dat alles in de functie volgens de linter klopt.

![image](https://github.com/user-attachments/assets/f3c954ac-4720-4b95-b7fe-c8061b3fd0a9)

De code coverage wordt berekent voor alle unit tests, er wordt gekeken of de in geteste files alle functies, lines, branches en statements bekeken en dus getest worden. Er wordt automatisch bij elke test dan een percentage per file gegeven, 100% betekent dat alles gecovered wordt en als dit niet het geval is kan je ook zien wat niet gecovered wordt. De bedoeling is dat alles 100% is maar als dat in de tijd niet mogelijk is dan is dat geen probleem.

![image](https://github.com/user-attachments/assets/3a6722e7-a39b-4cdf-be85-7b2df5742e48)

![image](https://github.com/user-attachments/assets/dc9e8bf4-d450-4cbb-9a4f-fc13ce07fdc6)
![image](https://github.com/user-attachments/assets/03ba9285-1ab2-4c45-a231-cac358997cb4)
![image](https://github.com/user-attachments/assets/6113d3cc-f8fc-421f-a32c-a68b43f9cc57)


## 3.1 Every sprint, de code coverage is increased, proven with output of metrics tools.

---