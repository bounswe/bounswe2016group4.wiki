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