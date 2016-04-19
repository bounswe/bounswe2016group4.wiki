# Test Cases

## TEST ID #3

**Test Case ID:** 3  

**Test Priority:** High  

**Module Name:** Advanced Search  

**Test Scenario:** Verify that filtered options in advanced search works  

**Description:** Test that changing filters in advanced search panel yields filtered results.  

**Test Designed by:** A. Seleme Topuz  

**Test Designed date:** 19.04.2016  

**Test Executed by:**  

**Test Execution date:**  

**Related Requirements:** 1.1.2.2 , 1.2.2.3 , 2.1.3.1

**Preconditions:**  The advanced search panel should be opened.

| Steps | Test Steps                                      | Test Data                | Expected Result                                           | Actual Result | Status |
|-------|-------------------------------------------------|--------------------------|-----------------------------------------------------------|---------------|--------|
| 1     | Filter 'wanted ingredients'                     | Banana                   | 'wanted ingredients' filter is set.                       |               |        |
| 2     | Filter 'unwanted ingredients'                   | Strawberry               | 'unwanted ingredients' filter is set.                     |               |        |
| 3     | Filter nutritional value: 'Calorie'             | 0-300                    | 'Calorie' filter is set.                                  |               |        |
| 4     | Filter nutritional value: 'Fat'                 | 0-10                     | 'Fat' filter is set.                                      |               |        |
| 5     | Filter nutritional value: 'Carbonhydrate'       | 20-30                    | 'Carbonhydrate' filter is set.                            |               |        |
| 6     | Filter nutritional value: 'Protein'             | 10-100                   | 'Protein' filter is set.                                  |               |        |
| 7     | Set text of the food                            | Muffin                   | Text of the food is set.                                  |               |        |
| 8     | Search for the filters                          | Search button is clicked | Redirect to the results page.                             |               |        |
| 9     | Look at one of the foods.                       | Egg McMuffin             | Redirect to the food page of 'Egg McMuffin'.              |               |        |
| 10    | Compare values of the food and filters entered. |                          | Filters and corresponding values of the food are matched. |               |        |

**Postconditions:** The recent page is the page of the selected food.   
  
## TEST ID #6

**Test Case ID:** 6  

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
  
  
# Test Cases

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
| 3     | Enter your social media info wrongly             | Fajita with Image                    | The login page will be returned.                                  |               |        |
| 4     | Share on Instagram                | T-Bone without Image                     | A error message will be seen.                                      |               |        |
| 5     | Share on Instagram       | Frog Legs with Image                   | Social Media login page will be opened.                           |               |        |
| 6     | Enter your social media name and password            | Frog Legs with Image                   | The Image will be loaded on your account.                                  |               |        |

**Postconditions:** You must check your social media account.
                       
 
