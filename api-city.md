# City

## findById

Description: Get a city by its id

Type: GET

URL: /city/id/:id?full

Parameters: 

|name |Type    |Description             |
|-----|--------|------------------------|
|id   |Integer |The id of the city to get |
|full |        |Optionnal, to return a full informations city data

## findByPostal

Description: Get a city by its postal code

Type: GET

URL: /city/postal/:code?full

Parameters: 

|name   |Type    |Description             |
|-------|--------|------------------------|
|postal |Integer |The postal code of the city to get |

Returns an array of cities

## findByInsee

Description: Get a city by its insee code (official code for french cities)

Type: GET

URL: /city/insee/:code

Parameters: 

|name |Type    |Description             |
|-----|--------|------------------------|
|code |Integer |The insee code of the city to get |

## search

## near


