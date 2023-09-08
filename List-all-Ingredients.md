# Description



# Format
## API Call

### Free key API Call
ht<span>tps://</span>www.thecocktaildb.com/api/json/v1/1/search/.php?i=**Ingredient_Name_**
* Replace **_Ingredient_Name_** with the cocktail name (e.g. Negroni)

### Subscriber API Call
ht<span>tps://</span>www.thecocktaildb.com/api/json/v2/**_API_Key_**/list/.php?i=**Ingredient_Name_**
* Replace **_API_Key_** with your API key
* Replace **_Cocktail_Name_** with the cocktail name (e.g. Negroni)

## JSON Return
Returns a JSON object of 'drinks' that contains an array of cocktails with key-pairs that provide information about it. The array will contain a maximum of 100 cocktails for the free API key.

### JSON Return Format
**A drinks object that contains an array of drinks with the following fields:**
| Key Name | Value |
|------------|-------------|
| `keyname` |  |

 
# Example

## API Call Example



### JSON Response Example