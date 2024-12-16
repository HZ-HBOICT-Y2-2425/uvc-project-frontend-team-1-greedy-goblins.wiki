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
Alle endpoints zullen beginnen met `/microservicemarket/`

### Categories
#### Alle categorieën
* **Endpoint**: `/microservicemarket/categorys`
* **Method**: GET
* **Omschrijving**: Krijg een lijst met alle categorien in de database.

#### Één specefieke categorie
* **Endpoint**: `/microservicemarket/category/:id`
* **Method**: GET
* **Omschrijving**: Krijg informatie over één specefieke categorie
* **Parameters**:
  * `id` (int) - Category ID

#### Voeg een categorie toe
* **Endpoint**: `/microservicemarket/category/add`
* **Method**: POST
* **Omschrijving**: Voeg een nieuwe category toe doormiddel van een query-call.
* **Query**:
  * name (string) - Naam van de categorie

#### Verwijder één categoerie
* **Endpoint**: `/microservicemarket/category/delete/:id`
* **Method**: DELETE
* **Omschrijving**: Hiermee kun je één specefieke ID verwijderen uit de database.
* **Parameters**:
  * id (int) - Category ID

#### Update één categorie
* **Endpoint**: `/microservicemarket/category/update/:id`
* **Method**: PUT
* **Omschrijving**: Update een category toe doormiddel van een query-call.
* **Parameters**:
  * id (int) - Category ID
* **Query (optioneel)**:
  * name (string) - Naam van de categorie

### Locaties
#### Alle locaties
* **Endpoint**: `/microservicemarket/locations`
* **Method**: GET
* **Omschrijving**: Een lijst van alle locaties in de database.

#### Één specefieke locatie
* **Endpoint**: `/microservicemarket/location/:id`
* **Method**: GET
* **Omschrijving**: Krijg één specefieke locatie te zien.
* **Parameters**:
  * ID (int) - Location ID

#### Voeg een locatie toe
* **Endpoint**: `/microservicemarket/location/add`
* **Method**: POST
* **Omschrijving**: Voeg een nieuwe locatie toe door middel van een query-call.
* **Query**:
  * name (string) - Naam van de locatie
  * desc (string) - Beschrijving van de locatie waar de markt zich bevindt.
  * adress (string) - Locatie van de markt

#### Verwijder één locatie
* **Endpoint**: `/microservicemarket/location/delete/:id`
* **Method**: DELETE
* **Omschrijving**: Verijwder één locatie uit de database.
* **Parameters**:
  * id (int) - Location ID

#### Update één locatie
* **Endpoint**: `/microservicemarket/location/update/:id`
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
* **Endpoint**: `/microservicemarket/MarketInfo`
* **Method**: GET
* **Omschrijving**: Krijg een lijst met alle Market's in de database. Elke markt heeft informatie uit de locaties en categorieën tabel.

#### Éen specefieke Market
* **Endpoint**: `/microservicemarket/MarketInfo/:id`
* **Method**: GET
* **Omschrijving**: Krijg één specefieke markt te zien.
* **Parameters**:
  * id (int) - MarketInfo ID

#### Favorieten
* **Endpoint**: `/microservicemarket/changeBoolean/:id`
* **Method**: PUT
* **Omschrijving**: Met deze call verander je de value bij het'favorite' key-value pair.
* **Parameters**:
  * id (int) - MarketInfo ID
* **Resultaat**:
  1. `true` --> `false`
  2. `false` --> `true`

## MicroserviceUser