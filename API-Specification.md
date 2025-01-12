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

**All Users**

- **Endpoint**: `GET /microserviceUser/users`
  - Volledige URI: `GET http://localhost:3010/microserviceUser/users`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle 'users' in de database.
<details>
  <summary>JSON Respons</summary>

```json
[
    {
        "UserID": 1,
        "Username": "John Doe",
        "Email": "JohnDoe@gmail.com",
        "Password": "password"
    }
]
```

</details>

- **Statuscodes**:
  - `200 OK`: Succesvolle respons


**Add User**

- **Endpoint**: `POST /microserviceUser/users`
  - Volledige URI: `POST http://localhost:3010/microserviceUser/users`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle collecties in de database.
- **Parameters**: Username (string), Email (string) & Password (string)
  - Voorbeeld URI: `http://localhost:3010/microserviceUser/users?Username=Brandon&Email=brandondebaat@gmail.com&Password=Wachtwoord123`
<details>
  <summary>JSON Respons</summary>

```json
{
    "message": "User created successfully",
    "user": {
        "UserID": 2,
        "Username": "Brandon",
        "Email": "brandondebaat@gmail.com",
        "Password": "Wachtwoord123"
    }
}
```

</details>

- **Statuscodes**:
  - `201 Created`: User created successfully
  - `400 Bad Request`: Username, Email, and Password are required inputs.
  - `409 Conflict`: Username or Email already exists.

**Bestellingen van één gebruiker**

- **Endpoint**: `GET /microserviceUser/users/:id/orders`
  - Volledige URI: `GET http://localhost:3010/microserviceUser/users/:id/orders`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle collecties in de database.
<details>
  <summary>JSON Respons</summary>

```json
{
    "UserID": 1,
    "Username": "John Doe",
    "Email": "JohnDoe@gmail.com",
    "Password": "password",
    "Orders": [
        {
            "OrderID": 101,
            "DiscountCodeID": 5,
            "UserID": 1,
            "Amount": 99.99,
            "PaymentDate": "2024-11-30"
        },
        {
            "OrderID": 134,
            "DiscountCodeID": 10,
            "UserID": 1,
            "Amount": 29.95,
            "PaymentDate": "2024-12-01"
        }
    ]
}
```

</details>

- **Statuscodes**:
  - `200 OK`: Succesvolle respons
  - `400 Bad Request`: User ID is required
  - `404 Not Found`: No user found with ID ${id}

**Alle bestellingen**

- **Endpoint**: `GET /microserviceUser/orders`
  - Volledige URI: `GET http://localhost:3010/microserviceUser/orders`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle bestellingen in de database.
<details>
  <summary>JSON Respons</summary>

```json
[
    {
        "OrderID": 101,
        "DiscountCodeID": 5,
        "UserID": 1,
        "Amount": 99.99,
        "PaymentDate": "2024-11-30"
    },
    {
        "OrderID": 134,
        "DiscountCodeID": 10,
        "UserID": 1,
        "Amount": 29.95,
        "PaymentDate": "2024-12-01"
    }
]
```

</details>

- **Statuscodes**:
  - `200 OK`: Succesvolle respons (JSON)

**Eén order**

- **Endpoint**: `GET /microserviceUser/orders/:id`
  - Volledige URI: `GET http://localhost:3010/microserviceUser/orders/:id`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van één specefieke order (id) in de database.
<details>
  <summary>JSON Respons</summary>

```json
{
    "OrderID": 101,
    "DiscountCodeID": 5,
    "UserID": 1,
    "Amount": 99.99,
    "PaymentDate": "2024-11-30"
}
```

</details>

- **Statuscodes**:
  - `200 OK`: Succesvolle respons
  - `400 Bad Request`: Order ID is required
  - `404 Not Found`: No order found with ID ${id}

**Users**

- **Endpoint**: `POST /microserviceUser/orders`
  - Volledige URI: `POST http://localhost:3010/microserviceUser/orders`
- **Method**: POST
- **Omschrijving**: Haal een lijst op van alle collecties in de database.
- **Parameters**: DiscountCodeID (int), UserID (int), Amount (int) & PaymentDate (date)
<details>
  <summary>JSON Respons</summary>

```json

```

</details>

- **Statuscodes**:
  - `200 OK`: Succesvolle respons
  - `400 Bad Request`: UserID, Amount, and PaymentDate are required inputs.
  - `404 Not Found`: No user found with ID ${UserID}

</details>

---

# MicroserviceCards
<details>
<summary>MicroserviceCard</summary>

**Collecties ophalen**
- **Endpoint**: `GET /microserviceCard/collecties`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/collecties`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle collecties in de database.
<details>
  <summary>JSON Respons</summary>

```json
[
    {
        "collectieID": 1,
        "Name": "Groente",
        "UncollectedKaart": "/kaarten/uncollected/Groente_uncollected.png",
        "kwartet": true,
        "kaarten": [
            {
                "kaartID": 1,
                "Name": "Wortels",
                "img": "/kaarten/groente/Groente_wortels.png",
                "collected": true
            },
            {
                "kaartID": 2,
                "Name": "Aardappels",
                "img": "/kaarten/groente/Groente_aardappels.png",
                "collected": false
            },
            {
                "kaartID": 3,
                "Name": "Radijs",
                "img": "/kaarten/groente/Groente_radijs.png",
                "collected": false
            },
            {
                "kaartID": 4,
                "Name": "Rode biet",
                "img": "/kaarten/groente/Groente_rode_biet.png",
                "collected": true
            }
        ]
    },
    {
        "collectieID": 2,
        "Name": "Zuivel",
        "UncollectedKaart": "/kaarten/uncollected/Zuivel_uncollected.png",
        "kwartet": true,
        "kaarten": [
            {
                "kaartID": 5,
                "Name": "Verse melk",
                "img": "/kaarten/zuivel/Zuivel_verse_melk.png",
                "collected": false
            },
            {
                "kaartID": 6,
                "Name": "Kaas",
                "img": "/kaarten/zuivel/Zuivel_kaas.png",
                "collected": true
            },
            {
                "kaartID": 7,
                "Name": "Yogurt",
                "img": "/kaarten/zuivel/Zuivel_yogurt.png",
                "collected": false
            },
            {
                "kaartID": 8,
                "Name": "Boter",
                "img": "/kaarten/zuivel/Zuivel_boter.png",
                "collected": true
            }
        ]
    },
    {
        "collectieID": 3,
        "Name": "Fruit",
        "UncollectedKaart": "/kaarten/uncollected/Fruit_uncollected.png",
        "kwartet": true,
        "kaarten": [
            {
                "kaartID": 9,
                "Name": "Aardbeien",
                "img": "/kaarten/fruit/Fruit_aardbeien.png",
                "collected": true
            },
            {
                "kaartID": 10,
                "Name": "Appels",
                "img": "/kaarten/fruit/Fruit_appels.png",
                "collected": true
            },
            {
                "kaartID": 11,
                "Name": "Peren",
                "img": "/kaarten/fruit/Fruit_peren.png",
                "collected": false
            },
            {
                "kaartID": 12,
                "Name": "Perziken",
                "img": "/kaarten/fruit/Fruit_perziken.png",
                "collected": false
            }
        ]
    },
    {
        "collectieID": 4,
        "Name": "Vlees",
        "UncollectedKaart": "/kaarten/uncollected/Vlees_uncollected.png",
        "kwartet": true,
        "kaarten": [
            {
                "kaartID": 13,
                "Name": "Kip",
                "img": "/kaarten/vlees/Vlees_kip.png",
                "collected": true
            },
            {
                "kaartID": 14,
                "Name": "Koe",
                "img": "/kaarten/vlees/Vlees_koe.png",
                "collected": true
            },
            {
                "kaartID": 15,
                "Name": "Varken",
                "img": "/kaarten/vlees/Vlees_varken.png",
                "collected": false
            },
            {
                "kaartID": 16,
                "Name": "Schaap",
                "img": "/kaarten/vlees/Vlees_schaap.png",
                "collected": false
            }
        ]
    },
    {
        "collectieID": 5,
        "Name": "Vis",
        "UncollectedKaart": "/kaarten/uncollected/Vis_uncollected.png",
        "kwartet": true,
        "kaarten": [
            {
                "kaartID": 17,
                "Name": "Zalm",
                "img": "/kaarten/vis/Vis_zalm.png",
                "collected": true
            },
            {
                "kaartID": 18,
                "Name": "Haring",
                "img": "/kaarten/vis/Vis_haring.png",
                "collected": true
            },
            {
                "kaartID": 19,
                "Name": "Kabeljauw",
                "img": "/kaarten/vis/Vis_kabeljauw.png",
                "collected": false
            },
            {
                "kaartID": 20,
                "Name": "Tonijn",
                "img": "/kaarten/vis/Vis_tonijn.png",
                "collected": false
            }
        ]
    }
]
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons

**Eén collectie ophalen**
- **Endpoint**: `GET /microserviceCard/collecties/:id`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/collecties/:id`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van één collectie in de database.
<details>
  <summary>JSON Respons</summary>

```json
{
    "collectieID": 1,
    "Name": "Groente",
    "UncollectedKaart": "/kaarten/uncollected/Groente_uncollected.png",
    "kwartet": true,
    "kaarten": [
        {
            "kaartID": 1,
            "Name": "Wortels",
            "img": "/kaarten/groente/Groente_wortels.png",
            "collected": true
        },
        {
            "kaartID": 2,
            "Name": "Aardappels",
            "img": "/kaarten/groente/Groente_aardappels.png",
            "collected": false
        },
        {
            "kaartID": 3,
            "Name": "Radijs",
            "img": "/kaarten/groente/Groente_radijs.png",
            "collected": false
        },
        {
            "kaartID": 4,
            "Name": "Rode biet",
            "img": "/kaarten/groente/Groente_rode_biet.png",
            "collected": true
        }
    ]
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons
  - `404 Not Found`: Collectie not found

**Eén kaart ophalen**
- **Endpoint**: `GET /microserviceCard/kaart`
  - Volledige URI: `GET http://localhost:3010/microserviceCard/kaart`
- **Method**: GET
- **Omschrijving**: Krijg de informatie van 1 kaart binnen één collectie.
- **Parameters**: collectieID (int) & kaartID (int)
<details>
  <summary>JSON Respons</summary>

```json
{
    "kaartID": 1,
    "Name": "Wortels",
    "img": "/kaarten/groente/Groente_wortels.png",
    "collected": true
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: Succesvolle respons
  - `400 Bad Request`: collectieID and kaartID are required
  - `404 Not Found`: collectie with ID ${collectieID} not found.
  - `404 Not FOund`: kaart with ID ${kaartID} not found in collectieID ${collectieID}.
  - `500 Internal Server Error`: Server error

**Update een collectie**
- **Endpoint**: `PUT /microserviceCard/collectie`
  - Volledige URI: `PUT http://localhost:3010/microserviceCard/collectie`
- **Method**: PUT
- **Omschrijving**: Update de collectie (kwartet) status van een collectie.
- **Parameters**: id (int)
<details>
  <summary>JSON Respons</summary>

```json
{
    "message": "Collectie status toggled",
    "collectieID": 2,
    "kwartet": false
}

OR

{
    "message": "Collectie status toggled",
    "collectieID": 2,
    "kwartet": true
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: Collectie status toggled
  - `400 Bad Request`: CollectieID is required
  - `404 Not Found`: Collectie not found.


**Update een kaart**
- **Endpoint**: `PUT /microserviceCard/kaart`
  - Volledige URI: `PUT http://localhost:3010/microserviceCard/kaart`
- **Method**: PUT
- **Omschrijving**: Update de status van een kaart zodra je deze 'gecollect' hebt.
<details>
  <summary>JSON Respons</summary>

```json
{
    "message": "Collected status toggled",
    "_kaartID": 1,
    "collected": false
}

OR

{
    "message": "Collected status toggled",
    "_kaartID": 1,
    "collected": true
}
```
</details>

- **Statuscodes**:  
  - `200 OK`: Collected status toggled
  - `400 Bad Request`: CollectieID and kaartID are required
  - `404 Not Found`: Collectie not found
  - `404 Not Found`: Kaart not found

**Discount code genereren**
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