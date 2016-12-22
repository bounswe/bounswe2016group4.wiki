# tag_user (POST)
### REQUEST
* 'tagged_user_id'
* 'tag_name'
* 'tag_id'
* 'tag_label'
* 'tag_description' 

### RESPONSE
* 'is_success'
* 'reason'  

# tag_food (POST)  
### REQUEST
* 'tagged_food_id'
* 'tag_name'
* 'tag_id'
* 'tag_label'
* 'tag_description'  
  
### RESPONSE
*  

#shortcut_semantic_search (GET)  
### REQUEST  
* 'search_text'   
 
### RESPONSE
* 'foods': Array of 'food_id', 'food_name', 'food_image'  
* 'users': Array of 'user_id', 'user_name', 'user_image'  

# get_consumption_history (GET)  
### REQUEST  
* 'user_id'
* 'setting' : 'daily', 'weekly', 'monthly', 'alltime' available so far.  
  
### RESPONSE  
* 'foods' : Array of 'food_id', 'food_name', 'food_image' and 'time_added'
* 'nutritional_values_dict' : Array of nutritional values ->
* 'protein_value' gr
* 'fat_value' gr
* 'carbohydrate_value' gr
* 'fiber_value' gr
* 'calorie_value' cal
* 'sugar_value' gr
* 'serving_weight_grams' gr
* 'vitamin_A' IU
* 'vitamin_C' mg
* 'vitamin_D' IU
* 'vitamin_E' mg
* 'vitamin_K' mcg
* 'thiamin' mg
* 'riboflavin' mg
* 'niacin' mg
* 'vitamin_B6' mg
* 'folatem' mcg
* 'vitamin_B12' mcg
* 'pantothenic_acid' mg
* 'choline' mcg
* 'calcium' mg
* 'copper' mg
* 'flouride' mg
* 'iron_Fe' mg
* 'magnesium' mg
* 'manganese' mg
* 'sodium_Na' mg
* 'phosphorus' mg
* 'selenium' mcg
* 'zinc' mg
* 'graph_dict': Array of monthly nutritional value graph on daily basis ->
* 'day_number'
* 'calorie_value'
* 'sugar_value'
* 'protein_value'
* 'carbohydrate_value'
* 'fat_value'  
  
# mark_as_eaten (POST)  
### REQUEST  
* 'user_id'
* 'food_id'  
  
### RESPONSE  
* 'is_success'
* 'reason'    

# get_user (GET)  
### REQUEST  
* 'user_id'  
  
### RESPONSE  
* 'user_name'
* 'user_nick'
* 'user_email_address'
* 'user_image'
* 'user_type'
* 'tag_list' : Array of 'tag_name', 'tag_id', 'tag_label', 'tag_description's.
* 'unwanted_ingredients'
* 'wanted_ingredients'
* 'protein_lower_bound'
* 'fat_lower_bound'
* 'carbohydrate_lower_bound'
* 'calorie_lower_bound'
* 'sugar_lower_bound'
* 'protein_upper_bound'
* 'fat_upper_bound'
* 'carbohydrate_upper_bound'
* 'calorie_upper_bound'
* 'sugar_upper_bound'
* 'foods' : Array of 'food_id', 'food_image', 'food_name's.  
  
#basic_search (GET)  
### REQUEST   
* 'user_id'
* 'search_text'  
  
### RESPONSE  
* 'food_set' : Food dicts filtered by search_text and user's eating preferences
* 'user_set' : Users, may be either a user or food server, filtered by search_text
* 'semantic_food_set' : Foods semantically found and filtered by user's eating preferences
* 'semantic_user_set' : Semantically found users, may be either a user or food server  
  
# advanced_search (GET)  
### REQUEST  
* 'search_text'
* 'protein_lower_bound'
* 'fat_lower_bound'
* 'carbohydrate_lower_bound'
* 'calorie_lower_bound'
* 'sugar_lower_bound'
* 'protein_upper_bound'
* 'fat_upper_bound'
* 'carbohydrate_upper_bound'
* 'calorie_upper_bound'
* 'sugar_upper_bound'
* 'rate_lower_bound'
* 'rate_upper_bound'
* 'wanted_list' : ['pepper','apple'...]
* 'unwanted_list' : ['pepper','apple'...]  
  
### RESPONSE  
* 'food_set' : Food dicts filtered by search_text and user's eating preferences==(food_name, food_id , food_image, calori value)  
* 'user_set' : Users, may be either a user or food server, filtered by search_text==(food_name, food_id , food_image , calori_value)  
* 'semantic_food_set' : Foods semantically found and filtered by user's eating preferences==(user_id,user_name,user_image)
* 'semantic_user_set' : Semantically found users, may be either a user or food server==(user_id,user_name,user_image)  
  
#get_eating_preferences (GET)  
### REQUEST  
* 'user_id'  
  
### RESPONSE  
* 'protein_lower_bound'
* 'fat_lower_bound'
* 'carbohydrate_lower_bound'
* 'calorie_lower_bound'
* 'sugar_lower_bound'
* 'protein_upper_bound'
* 'fat_upper_bound'
* 'carbohydrate_upper_bound'
* 'calorie_upper_bound'
* 'sugar_upper_bound'
* 'wanted_list' ['pepper','apple'...]
* 'unwanted_list' ['pepper','apple'...]  
  
# update_eating_preferences (POST)  
### REQUEST  
* 'user_id'
* 'protein_lower_bound'
* 'fat_lower_bound'
* 'carbohydrate_lower_bound'
* 'calorie_lower_bound'
* 'sugar_lower_bound'
* 'protein_upper_bound'
* 'fat_upper_bound'
* 'carbohydrate_upper_bound'
* 'calorie_upper_bound'
* 'sugar_upper_bound'
* 'wanted_list' : ['pepper','apple'...]
* 'unwanted_list' : ['pepper','apple'...]  
  
### RESPONSE  
* ''  
  
# update_diet_page (GET)  
### REQUEST   
* empty  
  
### RESPONSE
* renders update eating preference page  
  
# search_semantic_tags (GET)  
* 'tag_name'  
  
### RESPONSE
* Array of semantic tags
* 'tag_name'
* 'tag_id'
* 'tag_label'
* 'tag_description'  
  
# rate_food  (POST)  
### REQUEST  
* 'food_id'
* 'rate_value' : Any value from 1.0 to 5.0  
  
### RESPONSE  
* 'is_success'
* 'reason'  
  
# comment_food (POST)  
### REQUEST  
* 'food_id'
* 'comment_text'  
### RESPONSE  
* 'is_success'
* 'reason'  
  
#get__food (GET)  
### REQUEST   
* 'food_id'  
  
### RESPONSE  
* 'serving_weight_grams'
* 'protein_value' g
* 'calorie_value' g
* 'fiber_value' g
* 'food_owner_id'
* 'food_recipe'
* 'food_description'
* 'food_image'
* 'food_name'
* 'fat_value'
* 'sugar_value'
* 'food_rate'
* 'food_id'
* 'carbohydrate_value'
* 'tag_list' : Array of 'tag_name', 'tag_id', 'tag_label', 'tag_description's.
* 'comments' : Array of 'user_id', 'user_name', 'comment_text's.  
  
# food_page (GET)  
### REQUEST  
* 'food_id'  
  
### RESPONSE  
*  renders food page  
  
# get_nutritional_values (GET)  
### REQUEST  
* 'ingredients' : should be in json format [{"ingredient":ing1, "value":val1},{"ingredient":ing2, "value": val2}]"  
  
### RESPONSE  
* 'calorie_value'
* 'serving_weight_grams'
* 'fat_value'
* 'fiber_value'
* 'carbohydrate_value'
* 'sugar_value'
* 'protein_value'  
  
# add_food (POST)  
### REQUEST  
* 'food_description'
* 'food_name'
* 'food_image' : should be a url
* 'food_owner'
* 'number_of_servings' : Identifies how many people are these ingredients of the food for.
* 'ingredients' : should be in json format [{"ingredient":ing1, "value":val1},{"ingredient":ing2, "value": val2}]"
* 'food_tags' : should be array of "tag_name" and "tag_id" "tag_label" "tag_description" given from semantic tag api.  
  
### RESPONSE  
* 'is_success' : if adding food process is successful or not
* 'reason' : if not successful, the reason of it  
  
# user_profile_page (GET)   
### REQUEST  
* 'user_id'  
  
### RESPONSE  
*   
  
# $ (GET)  
### REQUEST  
*  
  
### RESPONSE 
  
#### if user is not food server
* 'recommendation' -> Array of JSONs of
* 'food_image'
* 'food_id'
* 'calorie_value'
* 'food_rate'
* 'food_name'  
  
#### if user is food server
* 'analysis_report'
*  -> 'most_commented_foods' -> Array of JSONs of
*  'food_image'
*  'food_id'
*  'food_name'
*  -> 'high_rated_foods' -> Array of JSONs of
*  'food_image'
*  'food_id'
*  'food_name'
*  -> 'consumed_number' -> An integer meaning how many times, foods of this food server are eaten.
*  -> 'most_consumed_foods' -> Array of JSONs of
*  'food_image'
*  'food_id'
*  'food_name'
*  -> 'last_comments' -> Array of JSONs of
*  'comment_id'
*  'comment_text'
*  'food_id'
*  'food_image'
*  'food_name'
*  'user_id'
*  'user_image'
*  'user_name'
*  -> 'comment_number' -> An integer meaning how many times, foods of this food server are commented.  
  
# get_home (GET)  
### REQUEST  
*  
  
### RESPONSE  
#### if user is not food server
* 'recommendation' -> Array of JSONs of
* 'food_image'
* 'food_id'
* 'calorie_value'
* 'food_rate'
* 'food_name'  
 
#### if user is food server
* 'analysis_report'
* -> 'most_commented_foods' -> Array of JSONs of
* 'food_image'
* 'food_id'
* 'food_name'
* -> 'high_rated_foods' -> Array of JSONs of
* 'food_image'
* 'food_id'
* 'food_name'
* -> 'consumed_number' -> An integer meaning how many times, foods of this food server are eaten.
* -> 'most_consumed_foods' -> Array of JSONs of
* 'food_image'
* 'food_id'
* 'food_name'
* -> 'last_comments' -> Array of JSONs of
* 'comment_id'
* 'comment_text'
* 'food_id'
* 'food_image'
* 'food_name'
* 'user_id'
* 'user_image'
* 'user_name'
* -> 'comment_number' -> An integer meaning how many times, foods of this food server are commented.  
  
# my_foods (GET)  
### REQUEST  
*  
  
### RESPONSE  
*  renders login page  
  
# validate_login (POST)  
### REQUEST  
* 'user_email_address'
* 'user_password'  
  
### RESPONSE  
*  
* DISCLAIMER: THIS METHOD MAY BE CHANGED. JUST FOR TEST FOR NOW.   
  
# logout   
### REQUEST  
*  
  
### RESPONSE  
* DISCLAIMER: THIS METHOD MAY BE CHANGED. JUST FOR TEST FOR NOW.     
  
# signup 
### REQUEST  
*  
  
### RESPONSE  
* renders signup page  
  
# sign_request (POST)  
### REQUEST  
* 'user_name'
* 'user_nick'
* 'user_email_address'
* 'user_password'
* 'user_image'
* 'user_type'  
  
### RESPONSE  
* renders home page  
  
# create_session 
### REQUEST  
* 
  
### RESPONSE 
* 'is_success' 
  
# android_login (GET)  
### REQUEST  
* 'user_email_address'
* 'user_password'  
  
### RESPONSE  
*  'user_id'  
  
# android_logout (GET)  
### REQUEST  
* 
  
### RESPONSE  
* 'is_success' 
  
 