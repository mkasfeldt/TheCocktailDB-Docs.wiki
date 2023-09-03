# Introduction

## The Cocktail DB API

[The Cocktail DB](https://www.thecocktaildb.com/) is an open, crowd-sourced database of drinks and cocktails from around the world. [The Cocktail DB](https://www.thecocktaildb.com/) provides an API for developers and other interested people to quickly find information about cocktails, ingredients and other cocktail related items and return the information in JSON format. 

Basic functionality of the API is free to use for development and educational purposes. A production key is required when publicly releasing an application and can be obtained by subscribing through Patreon at [The Cocktail DB Patreon Supporter](https://www.patreon.com/thedatadb) for $3.00 a month. 

The production key provides access to advanced features: multiple ingredient filters, latest images, random images, popular cocktails, and recently added cocktails. The production key ([available through Patreon subscription](https://www.patreon.com/thedatadb)) allows query results of over 100 items. Additionally, the production key provides access to adding your own cocktails and images to the database that can be used and enjoyed by others!

## Rate Limits

The free API key allows up to 100 results per query for most search calls. The production API key provides the full results of all search calls and allows the adding of new cocktails and images.

## Schema

API calls that require an API key will follow the below schema:

ht<span>tps://</span>www.thecocktaildb.com/api/json/v1/{{**_Your_API_Key_**}}/{{**_API_Call_**}}.php{{**_Required/Optional_Querry_String_**}}



