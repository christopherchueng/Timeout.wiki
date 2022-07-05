## `Sign Up / Registration`
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
 * When I'm on `/register`:
   * I would like to be able to enter my first name, last name, email, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
     * So that I can seamlessly access the site's functionality
   * After completion of the sign-up form, a dashboard will be created and associated with my account. Then I would like to be redirected to the dashboard page
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
   * So that I can try again without needing to refill forms I entered valid data into.

## `Log in`
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on `/login`:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
    * So that I can seamlessly access the site's functionality
    * After completion of the log in form I would like to be redirected to the dashboard page.
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## `Demo User`
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/register` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  When I'm on either `/register` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## `Log Out`
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Stories.
      * So that I can easily log out to keep my information secure.

## `Read Dashboard`
* As a logged in user, I want to be able to view the dashboard that houses all the alarms and alarm lists
  * When I'm on `/`:
    * I can view my independent alarms and alarm lists
    * There will also be a time clock provided

## `Create Alarm List`
* As a logged in user, I want to be able to create an alarm list.
  * When I'm on `/dashboard`:
    * I can create and submit a new alarm list through a modal.

## `Read Alarm List`
* As a logged in user, I want to be able to view alarm list that I have created.
  * When I'm on `/dashboard`:
    * I can view all my alarm lists.

## `Update Alarm List`
* As a logged in user, I want to be able to edit my alarm list by clicking an Edit button associated with the alarm list.
  * When I'm on `/dashboard`:
    * When I click the "Edit" button:
      * A text box will appear in place to change the name of the alarm list.

## `Delete Alarm List`
* As a logged in user, I want to be able to delete my alarm list by clicking an Delete button associated with the alarm list.
  * When I'm on `/dashboard`:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete an alarm list and all of the associated alarms.

## `Create Alarm`
* As a logged in user, I want to be able to create an alarm.
  * A 'create' button will be on available on all page.
  * When clicked:
    * I will be directed to the `/create` page.
    * A form will be provided asking for the time, meridiem, sound (bonus), repeat, snooze, and add to a specific alarm list.

## `Read Alarm`
* As a logged in user, I want to be able to view alarms that I have created.
  * When I'm on `/dashboard`:
    * I can view all alarms.
  * When I'm on `/alarm_list/:id`:
    * I can view the alarms that are under a specific alarm list.

## `Update Alarm`
* As a logged in user, I want to be able to edit my alarm.
  * When I'm on `/dashboard`:
    * When I click the "Edit" button:
      * I will be directed to the `/update` page.
      * A form will be provided asking for the time, meridiem, sound (bonus), repeat, snooze, and add to a specific alarm list.
      
## `Delete Alarm`
* As a logged in user, I want to be able to delete my alarm.
  * When I'm on `/dashboard`:
    * When I click the "Delete" button a modal confirmation will be shown.
    * I can click "Confirm Delete" to permanently delete the alarm.