# LG Hub API Documentation

## Basis URL (API Gateway) 🌐
Alle endpoints in dit document worden aangeroepen via de volgende gateway-URL:  
`http://localhost:3010`

Alle responses zijn in JSON-formaat.

---
# MicroserviceMarket
<details>
  <summary>MicroserviceMarket</summary>

Alle endpoints beginnen met `/microserviceMarket`.

**Categories 📁**

**Alle categorieën**
- **Endpoint**: `GET /microserviceMarket/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceMarket/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
{
  "meta": {
    "tile": "List of categorys",
    "date": "November 2024"
  },
  "categorys": [
  {
    "CategoryID": 1,
    "Name": "Kaas",
    "Products": [
      {
        "ProductID": 1,
        "Name": "Goudse Kaas - 400 g",
        "Price": 2.45,
        "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
      },
      ...
    ]
  },
    {
      "CategoryID": 2,
      "Name": "Melk",
      "Products": [
        { "ProductID": 6, "Name": "Halfvolle Melk - 1L", "Price": 1.10, "Image" : "https://images.pexels.com/photos/248412/pexels-photo-248412.jpeg?auto=compress&cs=tinysrgb&w=1260&h=750&dpr=1.jpg"},
...
      ]
    },
]
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Één specifieke categorie**
- **Endpoint**: `/microserviceMarket/categories/:id`
  - Volledige URI: `GET http://localhost:3010/microserviceMarket/categories/:id`
- **Method**: GET
- **Omschrijving**: Haal details op van een specifieke categorie.
- **Parameters**:
  - `id` (int) - ID van de categorie
<details>
  <summary>JSON Respons</summary>

  ```json
  [
    {
      "CategoryID": 1,
      "Name": "Kaas",
      "Products": [
        {
          "ProductID": 1,
          "Name": "Goudse Kaas - 400 g",
          "Price": 2.45,
          "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
        },
        {
          "ProductID": 2,
          "Name": "Parmezaanse Kaas - 200 g",
          "Price": 2.95,
          "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
        },
        {
          "ProductID": 3,
          "Name": "Brie - 200 g",
          "Price": 1.9,
          "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
        },
        {
          "ProductID": 4,
          "Name": "Geitenkaas - 300 g",
          "Price": 3.1,
          "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
        },
        {
          "ProductID": 5,
          "Name": "Cheddar - 250 g",
          "Price": 3.25,
          "Image": "https://images.pexels.com/photos/14544601/pexels-photo-14544601.jpeg?auto=compress&cs=tinysrgb&w=600"
        }
      ]
    }
  ]
  ```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons
  - `404 Not Found`: Categorie niet gevonden

**Voeg een categorie toe**
- **Endpoint**: `/microserviceMarket/categories`
  - Volledige URI: `POST http://localhost:3010/microserviceMarket/categories`
- **Method**: POST
- **Omschrijving**: Voeg een nieuwe categorie toe.
- **Body (JSON)**:
  ```json
  { "name": "Elektronica" }
  ```
- **Response**:
  ```json
  { "message": "Categorie succesvol toegevoegd" }
  ```
- **Statuscodes**:  
  - `201 Created`: Categorie toegevoegd
  - `400 Bad Request`: Ongeldig verzoek

**Verwijder één categorie**
- **Endpoint**: `/microserviceMarket/categories/:id`
  - Volledige URI: `DELETE http://localhost:3010/microserviceMarket/categories/:id`
- **Method**: DELETE
- **Omschrijving**: Verwijder een specifieke categorie uit de database.
- **Parameters**:
  - `id` (int) - ID van de categorie
- **Response**:
  ```json
  { "message": "Categorie succesvol verwijderd" }
  ```
- **Statuscodes**:  
  - `200 OK`: Succesvol verwijderd
  - `404 Not Found`: Categorie niet gevonden

---

**Error handling 🔧**
Alle endpoints gebruiken gestandaardiseerde HTTP-statuscodes om fouten te communiceren. Hieronder staan veelvoorkomende foutcodes:

- **400 Bad Request**: Ongeldig verzoek (bijv. ontbrekende verplichte velden)
  ```json
  { "error": "Het veld 'name' is verplicht" }
  ```

- **404 Not Found**: Gevraagd item niet gevonden
  ```json
  { "error": "Categorie met ID 99 niet gevonden" }
  ```

- **500 Internal Server Error**: Serverfout
  ```json
  { "error": "Interne serverfout, neem contact op met support" }
  ```

---

**Voorbeeld Use-case 🛒**
Een gebruiker wil een lijst van alle categorieën bekijken en een nieuwe categorie toevoegen:

1. **GET `/microserviceMarket/categories`**
   - Gebruiker krijgt een lijst van categorieën.
2. **POST `/microserviceMarket/categories`**
   - De gebruiker voegt een nieuwe categorie toe, zoals "Boeken".
   - Respons: `201 Created` met een succesbericht.

---

</details>

---

# MicroserviceUser
<details>
<summary>MicroserviceUser</summary>
</details>

---

# MicroserviceCards
<details>
<summary>MicroserviceCard</summary>

**Collecties**
- **Endpoint**: `GET /microserviceCard/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Collecties**
- **Endpoint**: `GET /microserviceCard/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Collecties**
- **Endpoint**: `GET /microserviceCard/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Collecties**
- **Endpoint**: `GET /microserviceCard/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Collecties**
- **Endpoint**: `GET /microserviceCard/categories`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.
<details>
  <summary>JSON Respons</summary>

```json
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Collecties**
- **Endpoint**: `POST/microserviceCard/getCode`
  - Volledige URI: `POST http://localhost:3010/microserviceCard/getCode`
- **Method**: POST
- **Omschrijving**: Genereer een "discount" code en plaats die in de database.
<details>
  <summary>JSON Respons</summary>

```json
{
    "message": "Discount code generated successfully.",
    "code": "99DV5wcVpJ3pesq5EZ"
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: `Discount code generated successfully`

</details>

---