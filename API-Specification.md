<!-- Dit is een template voor het format per URL

### <Hoofd categorie>
#### <Sub categorie>
* **Endpoint**: ``
* **Method**: GET/POST/PUT/DELETE
* **Omschrijving**: 
* **Parameters** (optioneel):
  * Parameter 1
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
* **Parameters** (optioneel):
  * `id` (int) - Category ID

## MicroserviceUser