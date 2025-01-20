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

De volgende tests worden uitgevoerd om te bekijken of de code nog goed werkt. Voor de testen in de backend uit te voeren kan je gewoon npm run test gebruiken, maar om tests uit te voeren in de Frontend moet je  node --experimental-vm-modules node_modules/jest/bin/jest.js gebruiken. Dit komt omdat de modules van test niet werken met import en export en wij doen dat wel. 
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
import { calculateORSRoute } from "../src/lib/calculators/distanceCalculator.mjs";  // adjust if the path is different
import { jest } from '@jest/globals';

// Mock the fetch function before testing
global.fetch = jest.fn();

describe("calculateORSRoute", () => {
  it("should correctly calculate distance and travel time from ORS API", async () => {
    // Mock a successful API response
    fetch.mockResolvedValueOnce({
      ok: true,
      json: async () => ({
        routes: [
          {
            summary: {
              distance: 20000,  // meters (20 km)
              duration: 1800,   // seconds (30 min)
            },
          },
        ],
      }),
    });

    const result = await calculateORSRoute(52.5, 13.4, 48.8, 2.3, "driving-car");

    expect(fetch).toHaveBeenCalledWith(
      "https://api.openrouteservice.org/v2/directions/driving-car",
      expect.objectContaining({
        method: "POST",
        headers: expect.any(Object),
        body: expect.any(String),
      })
    );
    expect(result).toEqual({ distanceKm: 20.0, travelTimeMinutes: 30 });
  });

  it("should throw an error for non-200 responses", async () => {
    fetch.mockResolvedValueOnce({
      ok: false,
    });

    await expect(calculateORSRoute(52.5, 13.4, 48.8, 2.3, "driving-car"))
      .rejects
      .toThrow("Fout bij het ophalen van routegegevens via OpenRouteService");
  });
});
```
</details> 
<details>
<summary>productEmissionCalculator.test (Frontend)</summary>

```
import { productEmissionCalculator } from "../src/lib/calculators/productEmissionCalculator.mjs"; // adjust if the path is different
import { writable } from "svelte/store";
import { jest } from '@jest/globals';

// Mocking Svelte store
jest.mock("$lib/stores/productsEmissionStore.js", () => ({
  productEmissionStore: writable({
    productEmissionStore: [
      { productID: 1, productEmission: 1.5 },  // 1st product emission factor
      { productID: 2, productEmission: 2.0 },  // 2nd product emission factor
    ],
  }),
}));

describe("productEmissionCalculator", () => {
  it("should calculate total emissions correctly based on order data", () => {
    const productsOrdered = [
      { id: 1, amountProduct: 3 }, // 3 * 1.5 = 4.5 kg
      { id: 2, amountProduct: 2 }, // 2 * 2.0 = 4.0 kg
    ];

    const totalEmissions = productEmissionCalculator(productsOrdered);
    expect(totalEmissions).toBe(28.9);
  });

  it("should return 0 emissions for an empty product list", () => {
    const totalEmissions = productEmissionCalculator([]);
    expect(totalEmissions).toBe(0);
  });

  it("should return 0 emissions if the product does not exist in the store", () => {
    const productsOrdered = [
      { id: 100, amountProduct: 5 },  // Product with no matching emission data
    ];

    const totalEmissions = productEmissionCalculator(productsOrdered);
    expect(totalEmissions).toBe(0);
  });
});
```
</details> 
<details>
<summary>categoryController.test (Backend)</summary>

```
// test/categoryController.test.js
const request = require("supertest");
const express = require("express");
const app = express();
app.use(express.json());

// Import the mock version of the controller
const {
  createCategory,
  getCategories,
  getCategory,
  deleteCategory,
  updateCategory,
} = require("./categoryController"); // This points to the new test version in the test folder

// Set up routes to use the mock controller
app.post("/categories", createCategory);
app.get("/categories", getCategories);
app.get("/categories/:id", getCategory);
app.delete("/categories/:id", deleteCategory);
app.put("/categories/:id", updateCategory);

// Tests
describe("Category Controller", () => {
  it("should create a category", async () => {
    const response = await request(app)
      .post("/categories")
      .send({ name: "New Category" });

    expect(response.status).toBe(201);
    expect(response.body).toHaveProperty("id");
    expect(response.body.name).toBe("New Category");
  });

  it("should fetch all categories", async () => {
    const response = await request(app).get("/categories");

    expect(response.status).toBe(200);
    expect(response.body).toHaveLength(1);
    expect(response.body[0]).toHaveProperty("id");
    expect(response.body[0]).toHaveProperty("name");
  });

  it("should fetch a single category by ID", async () => {
    const response = await request(app).get("/categories/1");

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty("id", "1");
    expect(response.body.name).toBe("Category 1");
  });

  it("should delete a category by ID", async () => {
    const response = await request(app).delete("/categories/1");

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty("message", "Category 1 deleted");
  });

  it("should update a category by ID", async () => {
    const response = await request(app)
      .put("/categories/1")
      .send({ name: "Updated Category" });

    expect(response.status).toBe(200);
    expect(response.body).toHaveProperty("id", "1");
    expect(response.body.name).toBe("Updated Category");
  });
});
```
</details> 

Als je de tests heb uitgevoerd met de bijbehorende commands krijg je het volgende terug 

![image](https://github.com/user-attachments/assets/e0cea1d6-b344-4d2c-a216-7b46d436d230)

## 2.1 unit tests are automatically executed inside the development pipeline.

Op het moment dat er iets naar git gepushed wordt, moet dat eerst door de pipeline, waar de applicatie gebouwd wordt. In het .yaml bestand waar de pipeline in staat hebben we een command toegevoegd die automatisch bij elke push de tests uitvoert. (voor meer uitleg hierover zie [CI/CD Pipeline](https://github.com/HZ-HBOICT-Y2-2425/uvc-project-frontend-team-1-greedy-goblins/wiki/CI-CD-Pipeline)):

![image](https://github.com/user-attachments/assets/5f583e33-de82-461f-91d4-a73afabaa17b)

En op het moment dat er iets naar github gepushed wordt onder het kopje actions in de stap build-and-test een test gerund:

![image](https://github.com/user-attachments/assets/8ed2f3ab-7037-4f56-9014-9725d5d1299d)

## 2.2 a linter is added to the pipeline and adjusted in accordance to the teams coding standards.

Wij hebben ervoor gekozen om aan ons project eslint als linter toe te voegen, dit is een open source project dat je helpt met het vinden van codeer fouten in je .js bestanden. Dit is hoe een standaard document eruit ziet:

![image](https://github.com/user-attachments/assets/d8581ce1-1ef5-4cbe-a8f7-2ffe80805b5f)

Dit is zeer gemakkelijk in een project waar je alleen maar werkt in .js bestanden, dit is namelijk zo in de backend, maar in de frontend werken we vooral met svelte. In eerdere versies was het mogelijk om dit soort andere bestanden te —extracten, maar sinds versie 9.0.0 is dat niet meer mogelijk, dus hebben we op een andere manier ze samen moeten laten werken. Namelijk door een plugin genaamd eslint-plugin-svelte, deze plugin heeft zijn eigen regels die alleen gelden voor svelte bestanden, maar alle eslint regels gelden hier ook voor, na een paar toegevoegde regels ziet het eslint.config.js bestand er zo uit:

![image](https://github.com/user-attachments/assets/300e31e8-405a-4def-aff3-6f791843b154)

We hebben ervoor gekozen om de enige file waar we typescript in hebben gebruikt te excluden uit de linter, omdat we het niet waard vonden om een typescript plugin toe te voegen aangezien het niet werkte.

![image](https://github.com/user-attachments/assets/736c411c-a8ee-4654-a247-2ab0adb5498b)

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