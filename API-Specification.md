# LG Hub API Documentation

## Basis URL (API Gateway) 🌐
Alle endpoints in dit document worden aangeroepen via de volgende gateway-URL:  
`http://localhost:3010`

Alle responses zijn in JSON-formaat.

---

## MicroserviceMarket 📦
Alle endpoints beginnen met `/microserviceMarket`.

### Categories 📁
#### Alle categorieën
- **Endpoint**: `/microserviceMarket/categories`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle categorieën in de database.

#### Één specifieke categorie
- **Endpoint**: `/microserviceMarket/category/:id`
- **Method**: GET
- **Omschrijving**: Haal details op van een specifieke categorie.
- **Parameters**:
  - `id` (int) - ID van de categorie

#### Voeg een categorie toe
- **Endpoint**: `/microserviceMarket/category/add`
- **Method**: POST
- **Omschrijving**: Voeg een nieuwe categorie toe.
- **Body (JSON)**:
  - `name` (string) - Naam van de categorie

#### Verwijder één categorie
- **Endpoint**: `/microserviceMarket/category/delete/:id`
- **Method**: DELETE
- **Omschrijving**: Verwijder een specifieke categorie uit de database.
- **Parameters**:
  - `id` (int) - ID van de categorie

#### Update één categorie
- **Endpoint**: `/microserviceMarket/category/update/:id`
- **Method**: PUT
- **Omschrijving**: Werk een specifieke categorie bij.
- **Parameters**:
  - `id` (int) - ID van de categorie
- **Body (JSON, optioneel)**:
  - `name` (string) - Nieuwe naam van de categorie

---

### Locaties 📍
#### Alle locaties
- **Endpoint**: `/microserviceMarket/locations`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle locaties.

#### Één specifieke locatie
- **Endpoint**: `/microserviceMarket/location/:id`
- **Method**: GET
- **Omschrijving**: Haal details op van een specifieke locatie.
- **Parameters**:
  - `id` (int) - ID van de locatie

#### Voeg een locatie toe
- **Endpoint**: `/microserviceMarket/location/add`
- **Method**: POST
- **Omschrijving**: Voeg een nieuwe locatie toe.
- **Body (JSON)**:
  - `name` (string) - Naam van de locatie
  - `description` (string) - Beschrijving van de locatie
  - `address` (string) - Adres van de locatie

#### Verwijder één locatie
- **Endpoint**: `/microserviceMarket/location/delete/:id`
- **Method**: DELETE
- **Omschrijving**: Verwijder een specifieke locatie.
- **Parameters**:
  - `id` (int) - ID van de locatie

#### Update één locatie
- **Endpoint**: `/microserviceMarket/location/update/:id`
- **Method**: PUT
- **Omschrijving**: Werk een specifieke locatie bij.
- **Parameters**:
  - `id` (int) - ID van de locatie
- **Body (JSON, optioneel)**:
  - `name` (string) - Nieuwe naam van de locatie
  - `description` (string) - Nieuwe beschrijving
  - `address` (string) - Nieuw adres

---

### MarketInfo 📊
#### Alle markten
- **Endpoint**: `/microserviceMarket/MarketInfo`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle markten, inclusief gekoppelde locatie- en categoriedetails.

#### Één specifieke markt
- **Endpoint**: `/microserviceMarket/MarketInfo/:id`
- **Method**: GET
- **Omschrijving**: Haal details op van een specifieke markt.
- **Parameters**:
  - `id` (int) - ID van de markt

#### Favorieten wijzigen
- **Endpoint**: `/microserviceMarket/changeBoolean/:id`
- **Method**: PUT
- **Omschrijving**: Verander de status van het "favoriet"-attribuut van een markt.
- **Parameters**:
  - `id` (int) - ID van de markt

---

## MicroserviceUser 👤
Alle endpoints beginnen met `/microserviceUser`.

### Gebruikers 👥
#### Alle gebruikers
- **Endpoint**: `/microserviceUser/users`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle gebruikers.

#### Gebruiker toevoegen
- **Endpoint**: `/microserviceUser/users/add`
- **Method**: POST
- **Omschrijving**: Voeg een nieuwe gebruiker toe.
- **Body (JSON)**:
  - `username` (string) - Gebruikersnaam
  - `email` (string) - E-mailadres (moet een geldig formaat hebben)
  - `password` (string) - Wachtwoord (geen hashing toegepast)

---

### Bestellingen (Orders) 🛒
#### Alle bestellingen
- **Endpoint**: `/microserviceUser/allOrders`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle bestellingen.

#### Één specifieke bestelling
- **Endpoint**: `/microserviceUser/Order/:id`
- **Method**: GET
- **Omschrijving**: Haal details op van een specifieke bestelling.
- **Parameters**:
  - `id` (int) - ID van de bestelling

#### Bestelling toevoegen
- **Endpoint**: `/microserviceUser/Order/add`
- **Method**: POST
- **Omschrijving**: Voeg een nieuwe bestelling toe.
- **Body (JSON)**:
  - `userId` (int) - ID van de gebruiker
  - `amount` (int) - Totale prijs
  - `paymentDate` (date) - Datum in `YYYY-MM-DD` formaat

---

### Combinatieroutes 🔗
#### Bestellingen per gebruiker
- **Endpoint**: `/microserviceUser/orderByUser/:id`
- **Method**: GET
- **Omschrijving**: Haal een lijst op van alle bestellingen per gebruiker.
- **Parameters**:
  - `id` (int) - Gebruikers-ID
