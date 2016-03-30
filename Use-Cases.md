|**NAME: SEARCH**|  
|---------|  
|**Actor**|  
| Guests Users and Registered Users|  
|**Preconditions**|  
|If a registered user wants to search, he/she should be logged into system in order to benefit features of a registered user.|  
|**Description**|  
|Search functionality of the system can be done by any user. In addition , registered users have more features while searching such as the system remembers his/her eating preferences and filter the results according to them.|  
|The advanced search can also be done by any user. All users can search for a food more specifically by selecting different filters in the advanced search panel.|   
|**Steps**|  
|1. Users enter a keyword on the search box for what he/she looks for.|  
|2. Additionally, users can open the advanced search panel by clicking a button next to the search box.|  
|3. Users click search button or Enter key in order to see search results.|  
|4. The users who clicked the search button will be redirected to the search page.|  
|5. Users can specify location, nutritional levels ( protein, calorie, fat etc.) and other eating preferences to filter results from the advanced search panel.|  
|6. If the search is done without opening and filtering the advanced search panel:|  
|6.1 Registered Users see the filtered results according to his/her eating preferences that he/she arranged in the profile page.|  
|6.2 Guest users see the filtered results according to the ratings of the results.|  
|7. If the search is done with opening and filtering the advanced search panel:|  
|7.1 Users see the filtered results according to the filtered settings on the advanced search panel.|  
|If a registered user, specified the filtering options as 'don't evaluate my eating preferences', then the filtered results will be shown according to the ratings of the results.|  
|**Postconditions**|  
|If a guest user did the search, system returns filtered results for the searched keyword.|  
|If a registered user did the search, system returns filtered results for the searched keyword and the eating preferences of the registered user.|  
|If a user did an advanced search, system returns filtered results for the searched keyword and filters.|  
|System arranges the filtered results according to their ratings and displays to the user in a paged manner (A page can contain a maximum number of results).|  
|If a registered user did the search, system adds the searched keyword to the search history to show him/her the most recently searched keywords.|  

|**NAME: ADD A FOOD**|  
|---------|  
|**Description**|  
| Food server adds food into their pages with ingredints info. Also, food servers should add suitable tags and clear photos.The system will calculate the nutrition values and add this with food info.|   
|**Actor**|  
|Food Server|  
|**Precondition**|  
|Food server must already have an account in the system and the food must have a unique name among other foods defined by the food server.|  
|**Steps**|   
|1. Food server must login to the system.|  
|2. Food server click the add a food button. |  
|3. Food server enters the name.|    
|4. Food server chooses category if food server catagorized the foods.|  
|5. Otherwise, food server needs to creeate new catagory.|  
|6. Food server inputs all the ingridients of the recipt with quantities such as 100 gr Mushroom, 20 gr onion.|    
|7. Food server labels the main contents of the food like mushroom,Kars Graver Chese.|  
|8. Food server adds suitable tags like Akdeniz Mutfagı,urfa mutfagı and So Hot(ACI).|  
|9. Food server adds a clear picture of the food.|  
|10. Food server adds a tips(hints)(üstüne kaşar koy,üzerine tereyag koyulur) about the foods.|   
|11. Food server clicks the done button.|  
|**Postconditions**|  
|The system will calculate the calories , protein, carbohydrate and fat values of the food.|  
|The system will show the recipt on the food server page.|  

 
|**NAME: RATING**|    
|---------|   
|**Actor**|  
|Registered Users|  
|**Goal**|  
|To rate a food server to show people how good this food server is and to rate the foods to show how this food is satisfactory and to rate the menu of the food servers to show.|  
|**Precondition**|  
|System shall provide the rating system|  
|**Steps**|  
|1. User will enter points over 5 to rate food servers, foods or the menu of food servers.|  
|2.User will click rate button.|  
|**Postcondition**|  
|System will add these ratings to the food servers’ profile page, foods’ page or the menu.|  
|System will not permit the user to rate a food, a food server and a menu more than once.|   


