USER  
id - long  
email - String  
password - String  
username - String  
city - String  
country - String  
followers - List <USER>  
following - List <USER>  
gender - String  
photoUrl - String  
foodLists - List<List<FOOD>>  
serverLists - List<List<SERVER>>  
eatenLists - List<FOOD>  
personalInfo - String   
removedTag - TAG  
history - List<HISTORY>  
+setPassword(String password)  
+setUserName(String username)  
+setPhotoUrl(String url)  
+addFollowing(USER following)  
+deleteFollowing(USER following)  
+addFood(FOOD food,List<FOOD> foodList)  
+deleteFood(FOOD food,List<FOOD> foodList)  
+addFoodList(List<Food> foodList)  
+deleteFoodList(List<Food> foodList)  
+addFoodServer(SERVER server,List<SERVER> serverList)  
+deleteFoodServer(SERVER server,List<SERVER> serverList)  
+addFoodServerList(List<SERVER> serverList)  
+deleteFoodServerList(List<SERVER> serverList)  
+addRemovedTag(TAG tag)  
+deleteRemovedTag(TAG tag)  
+addHistory(HISTORY history)  
+removeHistory(HISTORY history)  


FOOD  
id - long  
name - String  
foodServer - SERVER  
info - String  
ingredientList - List<INGREDIENT>  
nutritionvalues - NUTRITION  
averageRate - double  
price - double  
commentList - List<COMMENT>  
tagList - List<TAG>  
foodPhotoUrl - String  
+deleteFood()  
+setName(String name)  
+setIngredients(List<INGREDIENT> ingredientList)  
+setNutrition(NUTRITION nutrition)  
+setPrice(double price)  
+addComment(COMMENT comment)  
+deleteComment(COMMENT comment)  
+addRate(int rate)  


SERVER  
id - long  
email- String  
password- String  
serverName - String  
serverInfo - String  
city - String  
country - String  
serverPhotoUrl - String  
commentList - List<COMMENT>  
averageRate - double  
tagList - List<TAG>  
serverMenus - List<MENU>  
+setName(String name)  
+addMenu(MENU menu)  
+removeMenu(MENU menu)  
+addTag(TAG tag)  
+removeTag(TAG tag)  
+addComment(COMMENT comment)  
+deleteComment(COMMENT comment)  
+addRate(int rate)  


MENU  
id - long  
name - String  
foods- List<FOOD>  
+deleteMenu()  


COMMENT  
id - long  
text - String  
commentOwner - USER  
+deleteComment()  


NUTRITION 
id - long  
calorie - double  
carbohydrateRatio - int  
proteinRatio - int  
fatRatio - int  

TAG 
id - long  
name - String  

HISTORY  
id - long  
day - int  
month - int  
year - int  
eatenFood - FOOD  
comment - COMMENT  
rate - int  
+deleteHistory() 