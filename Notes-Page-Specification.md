### Authors
Louis Chuo<br>
Darpan Kapadia<br>
Corban Draper<br>

### Description
This page allows users to log in notes for their other flatmates. There are three versions of notes that the user can make: plain, secret and wifi. Plain is a normal text note, secret is a password style text that can be revealed with a press of a button, and wifi is the same as secret but with the added QR code of the password. Note that secret is not password protected, only hidden until the press of a button reveals it, as such, other flatmates have access to it. A use example would be for Flatmate A discovering that someone left their keys on the ground. They then make a plain note to inform the other flatmates of this, and states where he placed it. When flatmate B then checks out the notes page and finds and retrieves their keys. 

### Specification
* Users can create Notes
    * Notes have a title, type and description
    * types vary how the notes are displayed on the page
    * "secret" hides the note with a password style text that can be revealed
    * "wifi" is similar to secret but with a QR code for the password added
* All users with access can edit title and description
* Users can delete notes


### Back-End
* Introduce a new 'notes' table with following columns:
  * id
  * name
  * value
  * type (enum with values 'PLAIN', 'SECRET', 'WIFI')
  * house
* Add endpoints:
  * GET /house/note
    * Retrieve all notes in the house
  * POST /house/note
    * Create a new note
  * PUT /house/note/{id}
    * Edit an existing note
    * Anyone in the house can edit any value
  * DELETE /house/notes/{id}
    * Delete a note
    * Anyone in the house can delete a note

### Front-End
* Add notes page to private router
* When a user creates a new note, a Modal will appear. This modal contains:
    * An input to enter the header for the note
    * List boxes are used to select the type of note to create. Based on what type of note
      is selected, it will show the corresponding inputs for that type.


### Images
#### Notes Page:
![Notes_Page](https://user-images.githubusercontent.com/68996358/161479510-84d1ee64-bf50-4404-bb2f-193a09247167.png)


#### Create Notes Page:
![Create_Note](https://user-images.githubusercontent.com/68996358/161479699-7d49e631-bcd4-4e9d-87e9-190659ab82b8.png)


#### Plain Note:  
![Plain_Note](https://user-images.githubusercontent.com/68996358/161480085-5c661f67-197a-443a-b9e2-04efc4806559.png)


#### Secret Note:
![Secret_Hide](https://user-images.githubusercontent.com/68996358/161480224-75072e5e-26cd-4c5a-8064-15097b79233b.png)
![Secret_Reveal](https://user-images.githubusercontent.com/68996358/161480251-f6735469-a091-42e2-ae0d-31ef41cffa55.png)


#### Wifi Note:
![WiFi](https://user-images.githubusercontent.com/68996358/161480408-91167ceb-3b97-47eb-bc73-2b7797532e55.png)
![QR_WiFi](https://user-images.githubusercontent.com/68996358/161480469-f7d26044-53f3-4c4a-9031-3a52119cfe0b.png)


