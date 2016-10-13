##Summary
Know what you eat is a web platform where its users can explore micro and macro nutrients in the food they are eating at the university mess hall, canteens and various restaurants. This platform will enable users to list the food on the system depending on their own personal preferences like vegan/vegetarian food or calorie restrictions etc. Users of this platform will also be able to give feedback about the food they ate by commenting about the food and food servers. Food servers will benefit from their customers’ feedback and they can learn about users' preferences to give better service to customers.

##Glossary
* **System**: The software project that we are developing, "Know What You Eat" platform.  

* **Guest User**: An unregistered user, only able to display and search food and food servers.  

 
* **Registered User**: A user who has registered to the system and created a user profile and is able to rate and comment foods and food servers.  

* **User profile**: Profile of a registered user where its owner could set his/her food preferences and add/update personal information.  

* **Food server**: In this system food server represent a restaurant, canteens or university mess halls.  

* **Consumption history**: History of food eaten by a specific registered user.  

* **Eating preferences**: food preferences of a registered user. Ex: vegan, vegetarian, calorie limits, food allergies, disliked foods etc.  

* **Food**: Other than being nutrient substance that people eat, for our platform food is a consumable that users could see its calorie values, indicate that they have eaten it and add comments about it. 
 
* **Comment**: Opinions of users about food or food servers. Comments shall only be able to include text and emojis.

* **Rate**: Indication of satisfaction level of costumers about the food they ate or service they get from food servers. It ranges from one to five. One being least satisfactory, five being most satisfactory.

* **Menu**: Menu consists of food and food servers and it is created by food servers. Users are able to rate and comment menus. 

* **List**: Lists are created by registered users. Users can add food, menu or food servers to their lists.

* **Semantic Tag**: Tags that have specific meanings for the object that is defined.


**1.User Requirements**  
  * 1.1 Guest Users  
      * 1.1.1 Guest users shall be able to register to the system.  
         * 1.1.1.1 Guest users shall provide a unique username and e-mail.
         * 1.1.1.2 Guest users shall verify their e-mail confirmation sent by the system.  
         * 1.1.1.3 Guest users shall be able to register as a food server or registered user.
      * 1.1.2 Guest users shall be able to search foods and food servers.
         * 1.1.2.1 Guest users shall be able to use limited semantic search.
         * 1.1.2.2 Guest users shall be able to search foods by advanced search by setting filters (ingredients, nutritional values, eating preferences, rate etc.).
         * 1.1.2.3 Guest users shall be able to search food servers according to their voting rates, number of votes, or locations.
      * 1.1.3 Guest users shall be able to change the language of the system.
      * 1.1.4 Guest users shall not be able to rate the foods or the food servers.  
  * 1.2 Registered Users
      * 1.2.1 Registered users shall be able to update the profile.
          * 1.2.1.1 Registered users shall update their eating preferences from their profile.
             * 1.2.1.1.1 Registered users shall be able to select nutritional value options.  (calorie, carbonhydrate, ..)
             * 1.2.1.1.2 Registered users shall be able to select eating preferences options. (vegan, vegetarian , ..)
             * 1.2.1.1.3 Registered users shall be able to select preferred food.
          * 1.2.1.2 Registered users shall be able to change their password. 
      * 1.2.2 Registered users shall be able to search foods and food servers.
          * 1.2.2.1 Found food and servers should be able to be listed in a sorted order in terms of rating and alphabetic.
          * 1.2.2.2 Registered users shall be able to use semantic search.
          * 1.2.2.3 Registered users shall be able to search foods by advanced search by setting filters (ingredients, nutritional values, eating preferences, etc.). 
          * 1.2.2.4 Registered users shall be able to search food servers according to their voting rates, number of votes, or locations.  
          * 1.2.2.5 Registered users shall be able to use advanced search with a different eating preference.  
      * 1.2.3 Registered users shall be able to evaluate the foods and food servers.  
          * 1.2.3.1 Registered users shall be able to mark a food as 'eaten'.  
          * 1.2.3.2 Registered users shall be able to comment about the satisfactory or complaints.  
          * 1.2.3.3 Registered users shall be able to rate the food servers or the foods served by them.  
      * 1.2.4 Registered users shall be able to see their consumption history.
      * 1.2.5 Registered users shall be able to create a list of foods, food servers and menus.
         * 1.2.5.1 The user shall be able to add a specific food to the list.
         * 1.2.5.2 The user shall be able to add a specific food server to the list.
         * 1.2.5.3 The user shall be able to add a specific menu to the list.
         * 1.2.5.4 The user shall be able to change visibility options of the list to other users.
         * 1.2.5.5 The list shall be named by the user who created it.
      * 1.2.6 Registered users shall be able to share foods and food servers on social media.  
          * 1.2.6.1 Registered users shall be able to link their food choices to Facebook and Twitter.  
          * 1.2.6.2 Registered users shall be able to upload photos to Instagram and label this application's official accounts.  
      * 1.2.7 Registered users shall be able to follow other registered users.  
          * 1.2.7.1 Registered users shall be able to show others list.
      * 1.2.8 Registered users shall be able to change the language of the system.
          * 1.2.8.1 The option to change the language shall be available from everywhere (all pages).  
      * 1.2.9 Registered users shall be able to add their food to the system.  
          * 1.2.9.1 These foods shall be tagged as user food by the system.  
          * 1.2.9.2 There shall be an option only to calculate nutriotional values but not add the food to the system.  
  * 1.3 Food Servers         
      * 1.3.1 Food servers shall be able to add their food.
          * 1.3.1.1 Food servers shall be able to add a description for a food.           
          * 1.3.1.2 Food servers shall be able to show the pictures of foods.  
          * 1.3.1.3 Food servers shall be able to show foods ingredients.  
          * 1.3.1.4 Food servers shall be able to show nutritional value of their foods.    
          * 1.3.1.5 Food servers shall be able to add semantic tags for food or restaurant.
          * 1.3.1.6 Food servers shall be able to add suggestions about the food.
             * 1.3.1.6.1 The suggestions should be related extra ingredients that make food much more delicious.
             * 1.3.1.6.2 The suggestions should be related with matching drinks with foods.
             * 1.3.1.6.3 The suggestions should be related with eating style of the food such as eating with hands or sticks.
          * 1.3.1.7 Food servers shall be able to show protein,carbohydrate,fat and caloric values of the food.
             * 1.3.1.7.1 The system shall calculate the those values by using the contents of the foods. 
      * 1.3.2 The profile page of food servers shall be able to be created by the food servers.  
          * 1.3.2.1  Food servers must be controlled and approved by developers to avoid fake food servers.  
      * 1.3.3 Food servers shall be able to give feedback about customers rates, comments and criticisms.  
          * 1.3.3.1 Food servers shall be able to give information about the choices of their customers.        
          * 1.3.3.2 Top rated, much demanded foods shall be able to be shown on their restaurant pages.   
      * 1.3.4 Food servers shall be able to update their location.
      * 1.3.5 Food servers shall be able to add relevant information (gsm, web-site, link to social media, etc.
      * 1.3.6 Food servers shall be able to create a menu of foods and food servers.
         * 1.3.6.1 The server shall be able to add a specific food the server serves to the menu.
         * 1.3.6.2 The server shall be able to change visibility options of the menu to other users.
         * 1.3.6.3 The menu shall be named by the server who created it.
         * 1.3.6.4 The menu shall be able to be rated or commented by registered users.
            
**2.System Requirements**
   * 2.1 Functional Requirements
      * 2.1.1 Registration 
         * 2.1.1.1 The system shall offer options for specific food preferences and location of user during registration aside from normal registration process.
         * 2.1.1.2 The system shall return the user with a confirmation e-mail after successful registration.
         * 2.1.1.3 The system shall not send any e-mails to the user if the user enables 'not want to get e-mails' option.
      * 2.1.2 Account Management
         * 2.1.2.1 The system shall be able to set a profile visible/invisible according to the settings of a profile.
         * 2.1.2.2 The system shall be able to activate/deactivate a profile according to user's choice.
         * 2.1.2.3 The system shall allow a user to see consumption history of another followed user.
         * 2.1.2.4 The system shall return a user with an e-mail if some other user follows he/she.
      * 2.1.3 Searching
         * 2.1.3.1 The system shall have a filtering system according to user choices.
         * 2.1.3.2 The system shall warn the users about their restricted food preferences by warning the user which this meal can be dangerous for you.
         * 2.1.3.3 The system shall warn the user if s/he exceeds thresholds(about calorie) which are specified by the user.
      * 2.1.4 Sorting
         * 2.1.4.1 The system shall be able to sort top rated / most eaten foods of a food server.
         * 2.1.4.2 The system shall be able to sort foods according to their ingredients, calories.
         * 2.1.4.3 The system shall remember eating preferences of a user and sort the foods according to it.
         * 2.1.4.4 The system shall be able to sort food servers according to their average ratings.
         * 2.1.4.5 The system shall provide 'popular' section of sorting to users, using a mixed algorithm of view count and rate popularity.
      * 2.1.5 Rating
         * 2.1.5.1 The system shall permit users to rate a food and a food servers once.
      * 2.1.6 Comment
         * 2.1.6.1 The system shall disable food servers to remove comments which consist of unsatisfied remarks about their foods. 
         * 2.1.6.2 Comments shall be visible to everyone.  
         * 2.1.6.3 Comments shall be be reported via a button.  
         * 2.1.6.4 Comments shall be set to hidden if the number of reports surpass a threshold.  
         * 2.1.6.5 Images shall be able to be added to comments.
      * 2.1.7 Sharing
         * 2.1.7.1 The system shall transfer the users to selected social media accounts while the users want to share on social media.
      * 2.1.8 History
         * 2.1.8.1 The system shall collect data from history of the registered users.
         * 2.1.8.2 The system shall present statistics to the users according to their consumptions history. (ex. calorie taken last week)   
            * 2.1.8.2.1 These statistics, those are on daily basis, shall be presented to the user more actively (ex. in the home page) to take the users attention.
      * 2.1.9 Recommendation
         * 2.1.9.1 The system shall provide recommended foods to the registered users on their home page.
         * 2.1.9.2 Recommended foods shall depend on the user's eating preferences.
         * 2.1.9.3 Recommended foods shall depend on the user's location.
         * 2.1.9.4 Recommended foods shall depend on overall ratings of the foods.  
         * 2.1.9.5 The system shall recommend foods according to the user's consumption history.
      * 2.1.10 Analysis Report
         * 2.1.10.1 The system shall provide and present an analysis of user feedback (overall rate of a food or food server, most rated comments to a food or food server) to the food servers.
         * 2.1.10.2 The system shall allow the food servers to answer back to the analysis report.  
         * 2.1.10.3 The system shall select most popular, most commented, etc. foods.
      * 2.1.11 Food  
         * 2.1.11.1 The system shall automatically calculate nutritional values of a food, taking ingredients from food servers as parameters.
   * 2.2 Non-Functional Requirements
       * 2.2.1 Portability
          * 2.2.1.1 The system shall have both Android application and Web version.
          * 2.2.1.2 The Web version shall run on Google Chrome, Mozilla Firefox, Internet Explorer and Safari.
       * 2.2.2 Performance
          * 2.2.2.1 The system shall respond to users at most 5 seconds.
       * 2.2.3 Language
          * 2.2.3.1 Language is English by default.
            * 2.2.3.1.1 Language shall be Turkish by default if the user is in Turkey.
            * 2.2.3.1.2 Language shall be English by default if the user is out of Turkey.
          * 2.2.3.2 Language shall be changable by user.
       * 2.2.4 Failure Management
          * 2.2.4.1 The system shall give appropriate messages for possible errors.
       * 2.2.5. Security
          * 2.2.5.1. The system shall assure the safety of the credentials of the users by using a hashing algorithm.
       * 2.2.6 General Restrictions
          * 2.2.6.1 The system shall only allows images with size of maximum of 2 mb.
          * 2.2.6.2 The system shall not permit registered users without e-mail verification to use functionalities of registered users.
          * 2.2.6.4 Web annotation model [https://www.w3.org/TR/annotation-model/](https://www.w3.org/TR/annotation-model/) must to be used for annotation for tagging.