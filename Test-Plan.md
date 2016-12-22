# Test Plan  

* In our test plan, we will aim to validate and verify our project so that we can demonstrate that the software meets its requirements. It is also required to detect errors when software is not behaving correctly. These errors may potentially be system crashes, incorrect computations, data corruption, etc. Therefore, we need to test the system accordingly. Furthermore, we need to test all system features and ensure that the system works as intended.    

* Github issues about testing shall require a label 'testing' so that we can know which issues are about testing. After a test has done and no defect has been found; it shall be shown as a comment in the issue. In other way, if a defect has been found, the developer who has found the defect shall add a new label 'defect' to the issue in order to indicate the defect to other developers. In each issue, there will be a template for us to point out testing features in an easily understandable way. We will also use that template for our test scenerios many of them given below.    

* Each team member, we shared a major feature of the system, and took responsibility of creating test scenarios about that feature. We did create some test scenarios already and will be carrying out the tests after implementation phase prior to releasing.

# Test Cases

## TEST ID #1    

**Test Case ID:** 1    

**Test Priority:** Moderate    

**Module Name:** Login and Register    

**Test Scenario:** For login verify e-mail and password is matched. For register verify all conditions to be registered.    

**Description:** Tests each sign in and sign up.     

**Test Designed by:** Kutay CANDAN   

**Test Designed date:** 20.04.2016    

**Test Executed by:**    

**Test Execution date:**    

**Related Requirements:** 1.1.1.1 , 1.1.1.2   

**Preconditions:**  User register page should be opened.  

| Steps | Test Steps                           | Test Data                  | Expected Result                      | Actual Result | Status |  
|-------|--------------------------------------|----------------------------|--------------------------------------|---------------|--------|  
| 1     | Enter Name and Surname               | Kutay Candan               | 'Name and Surname' is entered.       |               |        |  
| 2     | Enter e-mail address                 | kutaycandan@gmail.com      | 'e-mail' is entered.                 |               |        |  
| 3     | Check e-mail is registered           | kutaycandan@gmail.com      | 'e-mail' isn't used before.          |               |        |  
| 4     | Enter password                       | 123456Candan               | 'password' is entered.               |               |        |  
| 5     | Check password                       |                            | 'password' is appropriate.           |               |        |  
| 6     | Enter password again                 | 123456Candan               | 'password2' is entered.              |               |        |  
| 7     | Check password2                      |                            | 'password' is equal 'password2'.     |               |        |  
| 8     | Select gender                        | Male                       | 'Gender' is selected.                |               |        |  
| 9     | Enter day of birth                   | 18/11/1995                 | 'Day of birth' is entered.           |               |        |  
| 10    | Enter city and country               | Istanbul Turkey            | 'City and Country' is entered.       |               |        |  
| 11    | Agree terms and conditions           |                            | 'Terms and Conditions' is agreed.    |               |        |  

**Postconditions:** User must verify his account via e-mail.  

## TEST ID #2

**Test Case ID:** 2  

**Test Priority:** Moderate  

**Module Name:** Eat Preferences  

**Test Scenario:** Verify that user can add an option to eat preferences and save it.  

**Description:** User select his or her eating preferences.  

**Test Designed by:** Gökberk Erüst  

**Test Designed date:** 26.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.2.1.1  

**Preconditions:**  
 * The tester should be a registered user
 * The tester must be logged into the system  
 * The tester must be clicked edit profile  

| Steps | Test Steps                     | Test Data                                | Expected Result                      | Actual Result  | Status |
|-------|--------------------------------|------------------------------------------|-------------------------------------|----------------|--------|
| 1     | Edit eat preference option     | Edit eat preference button clicked       | eat preference table is shown        |                |        |
| 2     | Add new eat preferences option | Add eat preference option button clicked | Eat preference option panel is shown |                |        |
| 3     | Choose a new option            | vegan                                    | "vegan" is added to options          |                |        |
| 4     | Save profile                   | Save profile button clicked              | Save and redirect to user's profile  |                |        |  
     

## TEST ID #3

**Test Case ID:** 3  

**Test Priority:** High  

**Module Name:** Advanced Search  

**Test Scenario:** Verify that filtered options in advanced search works  

**Description:** Test that changing filters in advanced search panel yields filtered results.  

**Test Designed by:** A. Seleme Topuz  

**Test Designed date:** 19.04.2016  

**Test Executed by:** Ekrem Öztürk 

**Test Execution date:**  22.12.2016

**Related Requirements:** 1.1.2.2 , 1.2.2.3 , 2.1.3.1

**Preconditions:**  The advanced search panel should be opened.

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Filter 'wanted ingredients'                     | Garlic                   | 'wanted ingredients' filter is set.                       |     Set.          |   PASS     |
| 2     | Filter 'unwanted ingredients'                   | Eggplant               | 'unwanted ingredients' filter is set.                     |        Set.        |   PASS     |
| 3     | Filter nutritional value: 'Calorie'             | 0-700                    | 'Calorie' filter is set.                                  |      Set.          |   PASS     |
| 4     | Filter nutritional value: 'Fat'                 | 0-25                     | 'Fat' filter is set.                                      |     Set.           |     PASS   |
| 5     | Filter nutritional value: 'Carbonhydrate'       | 20-175                    | 'Carbonhydrate' filter is set.                            |        Set.        |    PASS    |
| 6     | Filter nutritional value: 'Protein'             | 10-110                   | 'Protein' filter is set.                                  |       Set.         |   PASS     |
| 7     | Set text of the food                            | Falafel                   | Text of the food is set.                                  |      Set.          |   PASS     |
| 8     | Search for the filters                          | Search button is clicked | Redirect to the results page.                             |        Results shown on the same page       |    PASS    |
| 9     | Look at one of the foods.                       | Falafel             | Redirect to the food page of 'Falafel'.              |     Redirected.          |    PASS    |
| 10    | Compare values of the food and filters entered. |                          | Filters and corresponding values of the food are matched. |               |        |

**Postconditions:** The recent page is the page of the selected food.   

## TEST ID #4

**Test Case ID:** 4  

**Test Priority:** Moderate  

**Module Name:** List Creation  

**Test Scenario:** Verify that adding a food to a list works.  

**Description:** A new food can be added to a specific list of user 

**Test Designed by:** Güney Dündar  

**Test Designed date:** 19.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.2.5.1 

**Preconditions:**  User should be on his home page.  

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Edit list   | Edit list button is clicked     |  Redirect to the edit lists page              
| 2    | Change an existing list   | Change an existing list button is clicked       | Redirect to the lists page
| 3   | Pick a list   | My Favourite Italian Foods               |Redirected to the My Favourite Italian Foods list                 
| 4   | Add a food   | Add a food button is clicked              |Redirect to search page.   
| 5    | Set text of food   | Lazanya            | Redirect to the results page.
| 6    | Add a food   | Add a food button is clicked     | Redirect to search page
| 7     | Pick a food  | Lazanya(Lazanye)            | Confirmation popup appeared
| 8     | Confirm   | Confirm button is clicked             | Food added popup appeared
| 9     | Check list   |             | Lazanya(Lazanye) added to the My Favourite Italian Foods list   
  
## TEST ID #5

**Test Case ID:** 5  

**Test Priority:** Moderate  

**Module Name:** Rate Food  

**Test Scenario:** Verify whether a user can rate a food  

**Description:** Test that a user can specify his/her opinion by rating the food

**Test Designed by:** Çağla Aksoy

**Test Designed date:** 25.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.2.3.3

**Preconditions:**  
 * The tester should be a registered user
 * The tester must be logged into the system
 * System shall provide rating system
 * There should be at least one food in the system

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Navigate to the page of the food which has not been rated before by the user                    | URL                 | Other users’ rates are visible for this food                       |               |        |
| 2     | Click the rate button                  |             | Rating scale from 1 to 5  is visible                |               |        |
| 3     | Select the rate value             |                     | Chosen rate can be seen                                  |               |        |
| 4     | Click on rate button               |                    | Rating of this food is updated                               |               |        |
**Postconditions:** The system will show this rating in the food’s page.   

## TEST ID #6

**Test Case ID:** 6  

**Test Priority:** Moderate  

**Module Name:** Comment Food  

**Test Scenario:** Verify if a user can comment a food  

**Description:** Test that a user can point out his/her opinion by commenting the food

**Test Designed by:** Doruk Demirci

**Test Designed date:** 26.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.2.3.2   1.3.3  1.3.6.4  

**Preconditions:**  
 * The commentator should be a registered user
 * The commentator must be logged into the system
 * The system shall provide a text box and "Add Comment" button.
 * There should be at least one food in the system

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Navigate to the page of the food                                                          | URL                 | Other users’ comments are visible for this food                       |               |        |
| 2     | Click the text box                  |           | Text box  is visible and "Add a comment" here is written by default              |               |        |
| 3     | Type a comment            |    "This meal is delicious, I recommend it to everyone."     | Typed text can be seen by the user.                                  |               |        |
| 4     | Click on "Add Comment" button               |                    | Comment of this food is updated                               |               |        |
**Postconditions:** The system will show this comment in the food’s page.  
  


## TEST ID #7  
**Test Case ID:**7 

**Test Priority:** Low  

**Module Name:** Share on Social Media  

**Test Scenario:** Verify that lists,foods and food servers could be shared on social media

**Description:** Test that system could be connected to social media accounts and share the contents correctly.

**Test Designed by:** Alptekin Orbay 

**Test Designed date:** 19.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.2.6.1 , 1.2.6.2  

**Preconditions:**  The food server page must be opened and the food must be in the menu or you must have the list in your account.

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Share on Twitter,Facebook                       | Fajita                  | Social Media account login page will be opened                       |               |        |
| 2     | Enter your social media name(swetest2016@gmail.com) and password(123456)                   | Fajita              |  Fajita will be loaded on your account                    |               |        |
| 3     | Enter your social media info wrongly             | Fajita                     | The login page will be returned.                                  |               |        |
| 4     | Share on Instagram                | T-Bone without Image                     | A error message will be seen.                                      |               |        |
| 5     | Share on Instagram       | Frog Legs with Image                   | Social Media login page will be opened.                           |               |        |
| 6     | Enter your social media name and password            | Frog Legs with Image                   | The Image will be loaded on your account.                                  |               |        |

**Postconditions:** You must check your social media account.
             
          
## TEST ID #8  

**Test Case ID:**8

**Test Priority:** High

**Module Name:** Add A Food 

**Test Scenario:** Verify that a food server could add a food

**Description:** Test that food servers could add new foods.

**Test Designed by:** Muhammed Nursoy

**Test Designed date:** 27.04.2016  

**Test Executed by:**  Seha Yiğit Güryol

**Test Execution date:**  22.12.2016

**Related Requirements:** 1.3.1.1 , 1.3.1.2 , 1.3.1.3 , 1.3.1.7

**Preconditions:**
 * The user must be a food server
 * The user should navigate to "add a food" page

 | Steps | Test Steps                          | Test Data             | Expected Result                                    | Actual Result | Status |
|-------|-------------------------------------|-----------------------|----------------------------------------------------|---------------|--------|
| 1     | enter name of food                  | hamburger             | given text is set                                  |      text written.         |    PASS    |
| 2     | enter a semantic tag for food              | fast food             | given text is set                                  |      text written.         |   PASS     |
| 3     | enter new ingredient and its amount | 50 gr hamburger bun   | 50 gr bun is added   |    added.          |  PASS      |
| 4     | enter new ingredient and its amount | 30 gr tomato          | 30 gr tomato is added      |       added.        |  PASS     |
| 5     | enter new ingredient and its amount | 50 gr meat            | 50 gr meat is added        |        added.       |  PASS     |
| 6     | enter new ingredient and its amount | 10 gr cheese          | 10 gr cheese is added      |        added.       |  PASS      |
| 8     | upload a photo of food              | a photo               |  link will set    |      link written in the text box         |    PASS    |
| 9     | add a description of food           | hamburger with cheese | description text is displayed                      |   description text is written            |   PASS    |
| 10    | calculate nutritional information  button pressed    |    press                   |  nutritional value calculated and shown.        |   calculated and shown            |     PASS   |  
| 11    | submit new food                     |                       | user redirected to his/her foods page         |    redirected to home page.           |    PASS    |
**Postconditions:** new food is added to food server's foods page. 