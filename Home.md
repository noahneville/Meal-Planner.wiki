Welcome to the group-project-1 wiki!


variable names: 

* cuisineType - input from cuisine type drop down menu
* proteinType - input from protein type drop down menu
* dietRestrictions - an array of all selected dietary restrictions
* recipeData - the object returned from Edemam API call
* wineData - the object returned from Spoonacular API call 
* foodId - food used to pair wine


Edamam codes:                                  
app_id=d1e52e14     
app_key=cd5289aff6cb193787a2baa6b251ec23        
apiUrl = "https://api.edamam.com/search?app_id=d1e52e14&app_key=cd5289aff6cb193787a2baa6b251ec23&q=pizza)    
//needs updated link

This image shows three primary properties returned from spoonacular for wine parings which include 1) pairedwines like ['merlot', "cabernet sauvignon" ...] 2) productMatches which has .title, .description, .price and the last of the three properties is 3) pairingText, describing in text in a couple lines more specifically how to choose your wine based upon which foods are you using within the foodId  For example, if steak is foodId, it talks about for a leaner steak, choose this wine and so on.

spoonacular key d2130512b2d04807b0aefd43f5d70f29
 
![image](https://user-images.githubusercontent.com/101463926/162016756-b7a63ab0-9535-4d7b-a45c-30751be5e86c.png)
