# Requirements

## Glossaries
* **Admin**: A person who can manage everything on the system.
* **Unregistered User**: A person who is anonymously viewing and searching posts, but can't do any editing.
* **Registered User**: A person who has an account, can share posts and can see others' profiles.
* **Special Registered User**: A person who has a registered user account, can share posts and events, and can see others' profiles.
* **Username**: A specific handle that is unique for each registered user.
* **Password**: A specific sequence of characters that will allow registered users to access to the system.
* **Musepost**: A post that may contain template album photos, audios and quotes.
* **Quote**: Text explanation of the post.
* **Event**: A post that may contain location, date, photos, album photos, audios and quotes.
* **Profile Page**: A page that holds information related to user.
* **Tag**: A keyword for classifying posts and events.
* **Muskeleton Frame**: Muskeleton frame is a frame that contains fixed livechat and navigation bar.

## 1.Functional Requirements
	
### 1.1. User Requirements

* **1.1.1. Unregistered Users**
   * **1.1.1.1. Register**
      * **1.1.1.1.1.** Unregistered users shall be able to register to the system.
      * **1.1.1.1.2.** Registration form contains mandatory fields which are username, password and e-mail address.
      * **1.1.1.1.3.** Unregistered Users shall be able to use authenticate with their Facebook accounts while registering.
   * **1.1.1.2.** Unregistered Users shall be able to search, browse for museposts, registered users and events.
   * **1.1.1.3.** Unregistered Users should not be able to create new museposts and events.
   * **1.1.1.4.** Unregistered Users should not be able to like or comment museposts and events.
   * **1.1.1.5.** Unregistered Users should not be able to visit any profile page.

* **1.1.2. Registered Users**
   * **1.1.2.1.** Registered users shall be able to login.
   * **1.1.2.2.** Registered users shall be able to share museposts.
   * **1.1.2.3.** Registered users shall be able to search for museposts, registered users and events.
   * **1.1.2.4.** Registered users shall be able to change his/her password and e-mail.
   * **1.1.2.5.** Registered users shall be able to leave a comment to a musepost and an event.
   * **1.1.2.6.** Registered users shall be able to like a musepost and an event.
   * **1.1.2.7.** Registered users shall be able to see a list of his/her museposts in their profile page.
   * **1.1.2.8.** Registered users shall be able to see a list of museposts and events that he/she liked.
    * **1.1.2.9. Special Registered Users**
        * **1.1.2.9.1.** Special Registered users shall be able to share events.
        * **1.1.2.9.2.** Special Registered users shall be able to see a list of his/her events in their profile page.

* **1.1.3. Musepost Features**
   * **1.1.3.1.** Registered Users shall be able to add photos to museposts.
   * **1.1.3.2.** Registered Users shall be able to add audio to museposts.
   * **1.1.3.3.** Registered Users shall be able to add video to museposts.
   * **1.1.3.4.** Registered Users shall be able to add quote to museposts.
   * **1.1.3.5.** Registered Users should be able to add tags to museposts.
   * **1.1.3.6. For Special Registered Users**
      * **1.1.3.6.1.** Special Registered Users shall be able to add photos to events.
      * **1.1.3.6.2.** Special Registered Users shall be able to add audio to events.
      * **1.1.3.6.3.** Special Registered Users shall be able to add video to events.
      * **1.1.3.6.4.** Special Registered Users shall be able to add quote to events.
      * **1.1.3.6.5.** Special Registered Users should be able to add tags to events.

* **1.1.4. Search Conditions**
   * **1.1.4.1.** Users shall be able to search museposts and events based on username.
   * **1.1.4.2.** Users shall be able to search museposts and events based on a specific text.
   * **1.1.4.3.** Users shall be able to search museposts and events based on tags.

* **1.1.5. Homepage**
   * **1.1.5.1.** Homepage shall contain a musepost form and muskeleton frame.
   * **1.1.5.2. For Registered Users**
      * **1.1.5.2.1.** Homepage shall contain a live feed.
   * **1.1.5.3. For Special Registered Users**
      * **1.1.5.3.1.** Homepage shall contain an event form.

* **1.1.6. Profile page**
   * **1.1.6.1.** Registered users shall be able to see their museposts and avatars.
   * **1.1.6.2.** Registered users should be able to edit their museposts and avatars.
   * **1.1.6.3.** Registered users should be able to delete their museposts and avatars.
   * **1.1.6.4. For Special Registered Users**
      * **1.1.6.4.1.** Registered users shall be able to see their events.
      * **1.1.6.4.2.** Registered users shall be able to edit their events.
      * **1.1.6.4.3.** Registered users shall be able to delete their past events.

* **1.1.7. Settings page**
   * **1.1.7.1.** Settings page shall contain profile settings and login credentials.
      * **1.1.7.1.1.** Profile settings consist of fullname, username, user bio.
      * **1.1.7.1.2.** Login credentials consist of user e-mail, user password.
      * **1.1.7.1.3.** Sharing settings consist of profile sharing and private account.
         * **1.1.7.1.3.1.** Profile sharing consists of profile photo, bio, fullname.
         * **1.1.7.1.3.2.** Private account is an account where posts can only be seen by the followers.

* **1.1.8. Muskeleton Frame**
   * **1.1.8.1.** Muskeleton frame contains fixed livechat and navigation bar.
   * **1.1.8.2. Navigation Bar**
      * **1.1.8.2.1.** A bar that contains search bar, profile page link, recommendation page link, notifications and menu.
      * **1.1.8.2.2. Menu**
         * **1.1.8.2.2.1.** A list that contains ads management page link, settings page link and log out.

### 1.2. System Requirements

* **1.2.1. Recommendation**
   * **1.2.1.1.** System shall recommend museposts.
      * **1.2.1.1.1.** Recommendations shall be based on likes.
      * **1.2.1.1.2.** Recommendations shall be based on location.
      * **1.2.1.1.3.** Recommendations shall be based on tags.
      * **1.2.1.1.3.** Recommendations shall be based on tags.
      * **1.2.1.1.4.** Recommendations shall be based on the date of the musepost.
      * **1.2.1.1.5.** Recommendations shall be based on the story text itself.



## 2. Nonfunctional Requirements

* **2.1. Security**
   * **2.1.1.** Database system shall be protected.
   * **2.1.2.** Privacy of user data shall be protected.
   * **2.1.3.** Passwords shall be at least 8 characters long and contain at least one number and one letter.
   * **2.1.4.** Passwords shall be stored in encrypted format.

* **2.2 Availability**
   * **2.2.1.** The application is expected to have a web and mobile (Android) client.
   * **2.2.2.** The language of the application shall be in English.
   * **2.2.3.** Users shall navigate to every page within the application using at most 3 links.

* **2.3 Annotation**
   * **2.3.1.** The W3C Web Annotation Data Model shall be used to annotate items.

* **2.4 Performance**
   * **2.4.1** The system should be able to respond to requests within 3 second with at least 16 mbit internet speed.