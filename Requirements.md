**1.User Requirements**  
  * 1.1 Guest Users  
      * 1.1.1 Guest users shall be able to registered to the system by unique e-mail and username.
      * 1.1.2 Guest users shall be able to search foods and food servers.
         * 1.1.2.1 Guest users shall use semantic tags.
         * 1.1.2.2 Guest users shall utilize advanced search by ingredients and meal names.
   * 1.2 Registered Users
      * 1.2.1 Registered users shall create own profiles and be able to update it.
         * 1.2.1.1 Registered users shall do pre-elimination about the food type and ingredients which is determined by already by the user.
       * 1.2.2 Registered users shall have search facilities as guest users do mentioned in 1.1.2
       * 1.2.3 Registered users shall evaluate the foods.
          * 1.2.3.1 Registered users shall comment about the satisfactory or complaints.
          * 1.2.3.2 Registered users shall rate the food servers or the foods served by them.
             * 1.2.3.2.1 The rates are visible for guest and registered users.
             * 1.2.3.2.2 The rates are cumulative and seen if exceeds the minimum limit(need some reference)
       * 1.2.4 Registered users shall store the experiences.
           * 1.2.4.1 Registered users shall create a list of foods and food servers.
           * 1.2.4.2 Registered users shall follow another user.
              * 1.2.4.1.1 Registered user shall be able to decide own visibility 
           * 1.2.4.3 Registered users shall track his consumption history.
 
   
**2.System Requirements**
   * 2.1 Functional Requirements
      * 2.1.1 Registration process
         * 2.1.1.1 The system shall offer options for specific food preferences and location of user during registration aside from normal registration process.
         * 2.1.1.2 The system shall return the user with a confirmation e-mail after successful registration.
         * 2.1.1.3 The system shall not send any e-mails to the user if the user enables 'not want to get e-mails' option.
         * 2.1.1.4 The system shall allow only the developers to create a food server account.
      * 2.1.2 Account Management
         * 2.1.2.1 The system shall be able to set a profile visible/invisible according to the settings of a profile.
         * 2.1.2.2 The system shall be able to activate/deactivate a profile according to user's choice.
         * 2.1.2.3 The system shall allow a user to see consumption history of another followed user.
         * 2.1.2.4 The system shall return a user with an e-mail if some other user follows he/she.
      * 2.1.3 Sorting
         * 2.1.3.1 The system shall be able to sort top rated / most eaten foods of a food server.
         * 2.1.3.2 The system shall be able to sort foods according to their price, ingredients, calories.
         * 2.1.3.3 The system shall remember eating preferences of a user and sort the foods according to it.
         * 2.1.3.4 The system shall be able to sort food servers according to their average ratings.

   * 2.2 Non-Functional Requirements
- restrictions about photo of a food (size, type)
- only viable locations can be entered
