# Description

The API call to list all cocktails with a specified name.

# Format
## API Call

### Free Key API Call
ht<span>tps://</span>www.thecocktaildb.com/api/json/v1/1/search.php?=**_Cocktail_Name_**
* Replace **_Cocktail_Name_** with the cocktail name (e.g. Negroni)

### Subscriber API Call ([Subscribe to The Cocktail DB through Patreon](https://www.patreon.com/thedatadb))
ht<span>tps://</span>www.thecocktaildb.com/api/json/v2/**_API_Key_**/search.php?=**_Cocktail_Name_**
* Replace **_API_Key_** with your API key
* Replace **_Cocktail_Name_** with the cocktail name (e.g. Negroni)

## JSON Return
Returns a JSON object of 'drinks' that contains an array of cocktails with key-pairs that provide information about it. The array will contain a maximum of 100 cocktails for the free API key.

### JSON Return Format
**A drinks object that contains an array of drinks with the following fields:**
| Key Name | Value |
|------------|-------------|
| `idDrink` | (integer) The cocktail ID. |
| `strDrink` | (string) The cocktail name. |
| `strDrinkAlternate` | (string) The cocktail's alternate name or `None` if none exists. |
| `strTags` | (string) A comma delimited string of the cocktail's classification(s). |
| `strVideo` | (string) The URL of a video about the cocktail  or `None` if none exists. |
| `strCategory` | (string) a comma delimited string of the cocktail's categories. |
| `strIBA` | (string) The International Bartenders Association classification of the cocktail or `None` if none exists. |
| `strAlcoholic` | (string) Alcoholic if the cocktail contains alcohol  or Non-Alcholic if the cocktail does not contain alcohol. |
| `strGlass` | (string) The type of glass for the cocktail. |
| `strInstructions` | (string) English instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsES` | (string) Spanish instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsDE` | (string) German instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsFR` | (string) French instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsIT` | (string) Italian instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsZH-HANS` | (string) Simplified Chinese instructions on how to make the cocktail or `None` if none exists. |
| `strInstructionsZH-HANT` | (string) Traditional instructions on how to make the cocktail or `None` if none exists. |
| `strDrinkThumb` | (string) The 100px by 100px thumbnail image of the cocktail or `None` if none exists. |
| `strIngredient1 to 15` | (string) Up to 15 ingredients can be used to make a drink. The first ingredient key name is strIngredient1 and the fifteenth is strIngredient15. Each field will contain an ingredient that is contained in the database or `None` if none exists. The list of ingredients can be found by using the [List All Ingredients](List-All-Ingredients) API call (**_Note:_** _this API call will only return 100 results unless you are using the subscriber version of the API call_). |
| `strMeasure1 to 15` | (string) Up to 15 measurements that correspond to the ingredients can be used to make a drink. The first measure key name is strMeasure1 and the fifteenth is strMeasure15. Each field will contain the measurement for the corresponding ingredient or `None` if none exists. |
| `strImageSource` | (string) The URL of the cocktail's image or `None` if none exists. |
| `strImageAttribution` | (string) The name of the person who contributed the image or `None` if none exists. |
| `strCreativeCommonsConfirmed` | (string) `Yes` if the image is part of Creative Commons or `No` if it is not. |
| `dateModified` | (date) The date the image has been modified or `None` if none exists. |
 
# Example

## API Call Example

`https://www.thecocktaildb.com/api/json/v1/1/search.php?s=Negroni`

### JSON Response Example

`{"drinks":[{"idDrink":"11003","strDrink":"Negroni","strDrinkAlternate":null,"strTags":"IBA,Classic","strVideo":"https:\/\/www.youtube.com\/watch?v=Y4LH0FQlU8Q","strCategory":"Ordinary Drink","strIBA":"Unforgettables","strAlcoholic":"Alcoholic","strGlass":"Old-fashioned glass","strInstructions":"Stir into glass over ice, garnish and serve.","strInstructionsES":null,"strInstructionsDE":"In ein Glas \u00fcber das Eis gie\u00dfen, garnieren und servieren.","strInstructionsFR":null,"strInstructionsIT":"Mescolare nel bicchiere con ghiaccio, guarnire e servire.","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/qgdu971561574065.jpg","strIngredient1":"Gin","strIngredient2":"Campari","strIngredient3":"Sweet Vermouth","strIngredient4":null,"strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"1 oz ","strMeasure2":"1 oz ","strMeasure3":"1 oz ","strMeasure4":null,"strMeasure5":null,"strMeasure6":null,"strMeasure7":null,"strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":"https:\/\/www.thecocktaildb.com\/drink\/11003","strImageAttribution":"TheCocktailDB.com","strCreativeCommonsConfirmed":"Yes","dateModified":"2015-08-18 15:12:07"},{"idDrink":"17248","strDrink":"French Negroni","strDrinkAlternate":null,"strTags":null,"strVideo":null,"strCategory":"Cocktail","strIBA":null,"strAlcoholic":"Alcoholic","strGlass":"Martini Glass","strInstructions":"Add ice to a shaker and pour in all ingredients.\nUsing a bar spoon, stir 40 to 45 revolutions or until thoroughly chilled.\nStrain into a martini glass or over ice into a rocks glass. Garnish with orange twist.","strInstructionsES":null,"strInstructionsDE":"F\u00fcge Eis in einen Shaker und gie\u00dfe alle Zutaten ein. R\u00fchren Sie mit einem Barl\u00f6ffel 40 bis 45 Umdrehungen oder bis zur vollst\u00e4ndigen Abk\u00fchlung. In ein Martini-Glas oder \u00fcber Eis in ein Rocks Glas abseihen. Mit Orangenspirale garnieren.","strInstructionsFR":null,"strInstructionsIT":"Versare tutti gli ingredienti in uno shaker con cubetti di ghiaccio.\r\nShakerare bene e filtrare in una coppetta da cocktail fredda.\r\nSpremi l'olio dalla scorza di limone sulla bevanda.","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/x8lhp41513703167.jpg","strIngredient1":"Gin","strIngredient2":"Lillet","strIngredient3":"Sweet Vermouth","strIngredient4":"Orange Peel","strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"1 oz","strMeasure2":"1 oz","strMeasure3":"1 oz","strMeasure4":"1","strMeasure5":null,"strMeasure6":null,"strMeasure7":null,"strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":null,"strImageAttribution":null,"strCreativeCommonsConfirmed":"No","dateModified":"2017-12-19 17:06:07"},{"idDrink":"178340","strDrink":"Garibaldi Negroni","strDrinkAlternate":null,"strTags":"Orange","strVideo":null,"strCategory":"Cocktail","strIBA":null,"strAlcoholic":"Alcoholic","strGlass":"Highball glass","strInstructions":"Mix together in a shaker and garnish with a simple orange slice. Fill your vitamin C and cocktail fix at the same time!","strInstructionsES":null,"strInstructionsDE":null,"strInstructionsFR":null,"strInstructionsIT":"Mescolare in uno shaker e guarnire con una semplice fetta d'arancia. Riempi la tua dose di vitamina C e cocktail allo stesso tempo!","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/kb4bjg1604179771.jpg","strIngredient1":"Gin","strIngredient2":"Campari","strIngredient3":"Orange Juice","strIngredient4":"Orange Peel","strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"30 ml","strMeasure2":"30 ml","strMeasure3":"90 ml","strMeasure4":"Garnish with","strMeasure5":"","strMeasure6":"","strMeasure7":"","strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":null,"strImageAttribution":null,"strCreativeCommonsConfirmed":"No","dateModified":null}]}`