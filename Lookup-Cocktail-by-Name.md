# Description

The free key API call to list all cocktails with a specified name.

# Format
## API Call

ht<span>tps://</span>www.thecocktaildb.com/api/json/v1/1/search/.php?=**_Cocktail_Name_**
* Replace **_Cocktail_Name_** with the cocktail name (e.g. Negroni)

## JSON Return
Returns a JSON object of 'drinks' that contains an array of cocktails. The array will contain a maximum of 100 cocktails for the free key
### JSON Return Format
**A drinks object that contains an array of drinks with the following fields**
| Field Name | Description |
|------------|-------------|
| `idDrink` | desc |
| `strDrink` | desc |
| `strDrinkAlternate` | desc |
| `strTags` | desc |
| `strVideo` | desc |
| `strCategory` | desc |
| `strIBA` | desc |
| `strAlcoholic` | desc |
| `strGlass` | desc |
| `strInstructions` | desc |
| `strInstructionsES` | desc |
| `strInstructionsDE` | desc |
| `strInstructionsFR` | desc |
| `strInstructionsIT` | desc |
| `strInstructionsZH-HANS` | desc |
| `strInstructionsZH-HANT` | desc |
| `strDrinkThumb` | desc |
| `strIngredient1` | desc |
| `strIngredient2` | desc |
| `strIngredient3` | desc |
| `strIngredient4` | desc |
| `strIngredient5` | desc |
| `strIngredient6` | desc |
| `strIngredient7` | desc |
| `strIngredient8` | desc |
| `strIngredient9` | desc |
| `strIngredient10` | desc |
| `strIngredient11` | desc |
| `strIngredient12` | desc |
| `strIngredient13` | desc |
| `strIngredient14` | desc |
| `strIngredient15` | desc |
| `strMeasure1` | desc |
| `strMeasure2` | desc |
| `strMeasure3` | desc |
| `strMeasure4` | desc |
| `strMeasure5` | desc |
| `strMeasure6` | desc |
| `strMeasure7` | desc |
| `strMeasure8` | desc |
| `strMeasure9` | desc |
| `strMeasure10` | desc |
| `strMeasure11` | desc |
| `strMeasure12` | desc |
| `strMeasure13` | desc |
| `strMeasure14` | desc |
| `strMeasure15` | desc |
| `strImageSource` | desc |
| `strImageAttribution` | desc |
| `strCreativeCommonsConfirmed` | desc |
| `dateModified` | desc |
 
# Example

## API Call

`https://www.thecocktaildb.com/api/json/v1/1/search.php?s=Negroni`

### JSON response

`{"drinks":[{"idDrink":"11003","strDrink":"Negroni","strDrinkAlternate":null,"strTags":"IBA,Classic","strVideo":"https:\/\/www.youtube.com\/watch?v=Y4LH0FQlU8Q","strCategory":"Ordinary Drink","strIBA":"Unforgettables","strAlcoholic":"Alcoholic","strGlass":"Old-fashioned glass","strInstructions":"Stir into glass over ice, garnish and serve.","strInstructionsES":null,"strInstructionsDE":"In ein Glas \u00fcber das Eis gie\u00dfen, garnieren und servieren.","strInstructionsFR":null,"strInstructionsIT":"Mescolare nel bicchiere con ghiaccio, guarnire e servire.","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/qgdu971561574065.jpg","strIngredient1":"Gin","strIngredient2":"Campari","strIngredient3":"Sweet Vermouth","strIngredient4":null,"strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"1 oz ","strMeasure2":"1 oz ","strMeasure3":"1 oz ","strMeasure4":null,"strMeasure5":null,"strMeasure6":null,"strMeasure7":null,"strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":"https:\/\/www.thecocktaildb.com\/drink\/11003","strImageAttribution":"TheCocktailDB.com","strCreativeCommonsConfirmed":"Yes","dateModified":"2015-08-18 15:12:07"},{"idDrink":"17248","strDrink":"French Negroni","strDrinkAlternate":null,"strTags":null,"strVideo":null,"strCategory":"Cocktail","strIBA":null,"strAlcoholic":"Alcoholic","strGlass":"Martini Glass","strInstructions":"Add ice to a shaker and pour in all ingredients.\nUsing a bar spoon, stir 40 to 45 revolutions or until thoroughly chilled.\nStrain into a martini glass or over ice into a rocks glass. Garnish with orange twist.","strInstructionsES":null,"strInstructionsDE":"F\u00fcge Eis in einen Shaker und gie\u00dfe alle Zutaten ein. R\u00fchren Sie mit einem Barl\u00f6ffel 40 bis 45 Umdrehungen oder bis zur vollst\u00e4ndigen Abk\u00fchlung. In ein Martini-Glas oder \u00fcber Eis in ein Rocks Glas abseihen. Mit Orangenspirale garnieren.","strInstructionsFR":null,"strInstructionsIT":"Versare tutti gli ingredienti in uno shaker con cubetti di ghiaccio.\r\nShakerare bene e filtrare in una coppetta da cocktail fredda.\r\nSpremi l'olio dalla scorza di limone sulla bevanda.","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/x8lhp41513703167.jpg","strIngredient1":"Gin","strIngredient2":"Lillet","strIngredient3":"Sweet Vermouth","strIngredient4":"Orange Peel","strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"1 oz","strMeasure2":"1 oz","strMeasure3":"1 oz","strMeasure4":"1","strMeasure5":null,"strMeasure6":null,"strMeasure7":null,"strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":null,"strImageAttribution":null,"strCreativeCommonsConfirmed":"No","dateModified":"2017-12-19 17:06:07"},{"idDrink":"178340","strDrink":"Garibaldi Negroni","strDrinkAlternate":null,"strTags":"Orange","strVideo":null,"strCategory":"Cocktail","strIBA":null,"strAlcoholic":"Alcoholic","strGlass":"Highball glass","strInstructions":"Mix together in a shaker and garnish with a simple orange slice. Fill your vitamin C and cocktail fix at the same time!","strInstructionsES":null,"strInstructionsDE":null,"strInstructionsFR":null,"strInstructionsIT":"Mescolare in uno shaker e guarnire con una semplice fetta d'arancia. Riempi la tua dose di vitamina C e cocktail allo stesso tempo!","strInstructionsZH-HANS":null,"strInstructionsZH-HANT":null,"strDrinkThumb":"https:\/\/www.thecocktaildb.com\/images\/media\/drink\/kb4bjg1604179771.jpg","strIngredient1":"Gin","strIngredient2":"Campari","strIngredient3":"Orange Juice","strIngredient4":"Orange Peel","strIngredient5":null,"strIngredient6":null,"strIngredient7":null,"strIngredient8":null,"strIngredient9":null,"strIngredient10":null,"strIngredient11":null,"strIngredient12":null,"strIngredient13":null,"strIngredient14":null,"strIngredient15":null,"strMeasure1":"30 ml","strMeasure2":"30 ml","strMeasure3":"90 ml","strMeasure4":"Garnish with","strMeasure5":"","strMeasure6":"","strMeasure7":"","strMeasure8":null,"strMeasure9":null,"strMeasure10":null,"strMeasure11":null,"strMeasure12":null,"strMeasure13":null,"strMeasure14":null,"strMeasure15":null,"strImageSource":null,"strImageAttribution":null,"strCreativeCommonsConfirmed":"No","dateModified":null}]}`