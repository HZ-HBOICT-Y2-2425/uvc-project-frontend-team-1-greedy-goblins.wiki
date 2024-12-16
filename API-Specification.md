<!-- Dit is een template voor het format per URL

### <Hoofd categorie>
#### <Sub categorie>
* **Endpoint**: ``
* **Method**: GET/POST/PUT/DELETE
* **Omschrijving**: 
* **Parameters**:
  * Parameter (type) - 1
-->

# LG Hub API Documentation
In dit bestand staan

## Basis URL (API Gateway)
Alle endpoints benoemed in dit artikel zullen opgeroepen worden via een gateway dit te bereiken is via de volgende URL:

`http://localhost:3010`

Alle responses zijn in een JSON format.

***

## MicroserviceMarket
Alle endpoints zullen beginnen met `/microserviceMarket`

### Categories
#### Alle categorieën
* **Endpoint**: `/microserviceMarket/categorys`
* **Method**: GET
* **Omschrijving**: Krijg een lijst met alle categorien in de database.

#### Één specefieke categorie
* **Endpoint**: `/microserviceMarket/category/:id`
* **Method**: GET
* **Omschrijving**: Krijg informatie over één specefieke categorie
* **Parameters**:
  * `id` (int) - Category ID

#### Voeg een categorie toe
* **Endpoint**: `/microserviceMarket/category/add`
* **Method**: POST
* **Omschrijving**: Voeg een nieuwe category toe doormiddel van een query-call.
* **Query**:
  * name (string) - Naam van de categorie

#### Verwijder één categoerie
* **Endpoint**: `/microserviceMarket/category/delete/:id`
* **Method**: DELETE
* **Omschrijving**: Hiermee kun je één specefieke ID verwijderen uit de database.
* **Parameters**:
  * id (int) - Category ID

#### Update één categorie
* **Endpoint**: `/microserviceMarket/category/update/:id`
* **Method**: PUT
* **Omschrijving**: Update een category toe doormiddel van een query-call.
* **Parameters**:
  * id (int) - Category ID
* **Query (optioneel)**:
  * name (string) - Naam van de categorie

### Locaties
#### Alle locaties
* **Endpoint**: `/microserviceMarket/locations`
* **Method**: GET
* **Omschrijving**: Een lijst van alle locaties in de database.

#### Één specefieke locatie
* **Endpoint**: `/microserviceMarket/location/:id`
* **Method**: GET
* **Omschrijving**: Krijg één specefieke locatie te zien.
* **Parameters**:
  * ID (int) - Location ID

#### Voeg een locatie toe
* **Endpoint**: `/microserviceMarket/location/add`
* **Method**: POST
* **Omschrijving**: Voeg een nieuwe locatie toe door middel van een query-call.
* **Query**:
  * name (string) - Naam van de locatie
  * desc (string) - Beschrijving van de locatie waar de markt zich bevindt.
  * adress (string) - Locatie van de markt

#### Verwijder één locatie
* **Endpoint**: `/microserviceMarket/location/delete/:id`
* **Method**: DELETE
* **Omschrijving**: Verijwder één locatie uit de database.
* **Parameters**:
  * id (int) - Location ID

#### Update één locatie
* **Endpoint**: `/microserviceMarket/location/update/:id`
* **Method**: PUT
* **Omschrijving**: Update één locatie door middel van een query-call.
* **Parameters**:
  * id (int) - Location ID
* **Query (optioneel)**:
  * name (string) - Naam van de locatie
  * desc (string) - Beschrijving van de locatie waar de markt zich bevindt.
  * adress (string) - Locatie van de markt

### MarketInfo
Deze call geeft een combinatie response van de Catgeroy en de Location databases, hierdoor kan je met één call alle info inzien die nodig is.
#### Alle Markets
* **Endpoint**: `/microserviceMarket/MarketInfo`
* **Method**: GET
* **Omschrijving**: Krijg een lijst met alle Market's in de database. Elke markt heeft informatie uit de locaties en categorieën tabel.

#### Éen specefieke Market
* **Endpoint**: `/microserviceMarket/MarketInfo/:id`
* **Method**: GET
* **Omschrijving**: Krijg één specefieke markt te zien.
* **Parameters**:
  * id (int) - MarketInfo ID

#### Favorieten
* **Endpoint**: `/microserviceMarket/changeBoolean/:id`
* **Method**: PUT
* **Omschrijving**: Met deze call verander je de value bij het'favorite' key-value pair.
* **Parameters**:
  * id (int) - MarketInfo ID
* **Resultaat**:
  1. `true` --> `false`
  2. `false` --> `true`

## MicroserviceUser
Alle endpoints zullen beginnen met `/microserviceUser`

### Gebruikers
#### Alle gebruikers
* **Endpoint**: `/microserviceUser/users`
* **Method**: GET
* **Omschrijving**: Hiermee krijg je een lijst van alle gebruikers in de database.

#### Gebruiker toevoegen
* **Endpoint**: `/microserviceUser/users/add`
* **Method**: POST
* **Omschrijving**: Hiermee kan je een nieuwe gebruiker toevoegen door middel van een query-call.
* **Query**:
  * Username (string) - Naam van de gebruiker.
  * Email (string) - Email van de gebruiker, moet een geldig email address zijn (moet een "@" bevatten en afsluiten met ".XYZ").
  * Password (string) - Wachtwoord van de gebruiker, er zal geen "Hash" worden toegepast.


### Bestellingen (Orders)
#### Alle bestellingen
* **Endpoint**: `/microserviceUser/allOrders`
* **Method**: GET
* **Omschrijving**: Krijg een lijst met alle bestellingen in de database.
#### Één specefieke bestelling
* **Endpoint**: `/microserviceUser/Order/:id`
* **Method**: GET
* **Omschrijving**: Krijg één specefieke bestelling te zien ipv van de hele lijst.
* **Parameters**:
  * id (int) - Order ID
#### Toevoegen van een bestelling
* **Endpoint**: `/microserviceUser/Order/add`
* **Method**: POST
* **Omschrijving**: Hiermee kan je een bestelling toevoegen aan de database via een query-call. [body?]
* **Query**:
  * UserID (int) - ID van de gebruiker aan wie je deze bestelling wilt koppelen.
  * Amount (int) - Totale kosten/prijs van de bestelling.
  * PaymentDate (date) - YYYY-MM-DD, Voeg de datum toe van wanneer de bestelling heeft plaatsgevonden.

### CombinatieRoutes
#### Bestelling per Gebruiker
* **Endpoint**: `/microserviceUser/orderByUser/:id`
* **Method**: GET
* **Omschrijving**: Hiermee krijg je een lijst van alle gebruikers met de bijbehorende bestellingen, het is een combinatie van de "Users" en "Orders" tabel.