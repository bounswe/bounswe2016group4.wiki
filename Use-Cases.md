# Use Case #1  

* Name: Sign Up As a User
* Actors: Guest Users 
* Goal: To create an account
* Preconditions:
   * A mail address that was not used before in this purpose is needed.
* Steps:
   *  Users click the Sign Up button.
   *  Users click the Sign Up as a User.
   *  Users enter their full names, nick names and also a valid e-mail address.
   *  Users must accept the system conditions by clicking the accept button.
* Post Conditions:
   * If email is valid and never used before, the user receive a confirmation e-mail.
   * User must confirm the registration by clicking the sent address.
   * If email is not valid, the system returns an warning message that describes the error.The password will be deleted, but the other fields stay unchanged.  

# Use Case #2  

* Name : Update Profile(Users) 
* Actors: Registered Users
* Goal: Update the personal 
* Preconditions:
   *  Users must have an valid account.
* Steps:
   *  Users will log in to the system.
   *  Users click the update profile.
   *  Users could enter the location.
   *  Users could enter common eating preferences as semantic tags.(vegan etc..)
   *  Users could enter the birthday.
   *  Users could click the done button.
   *  Users could add a photo for profile picture.
* Post Conditions:
   *  The system will demand the password again.  

# Use Case #3  

  * Name: Forgot Password
  * Actors: Registered Users and Food Server
  * Goal: The recreation of the password
  * Preconditions: 
     * The user must remember the e-mail address that is used for registration.
  * Steps:
     * In the login page, the user must click the forgot password button.
     * In the new page, the system will require a valid e-mail address. User enter the e-mail address.
  * Post conditions:
      * If the e-mail is valid, a link to the password generation is sent to the e-mail address.
      * If the e-mail is not valid, the system will return a error message and password forgot page will open again.
      * If the e-mail is sent, the user go to the link and regenerate her password.
  
   

  