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

## MicroserviceUser