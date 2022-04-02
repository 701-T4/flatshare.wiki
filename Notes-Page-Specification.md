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
![Notes_page](https://user-images.githubusercontent.com/68876594/161355658-822a0945-2ebd-4b8d-9560-c68db097ad60.PNG)

#### Create Notes Page:
![create_note](https://user-images.githubusercontent.com/68876594/161355693-571655ad-eb7b-46d4-a704-d5c699422678.PNG)

#### Plain Note:  
![plain_note](https://user-images.githubusercontent.com/68876594/161355716-85d20cef-b3c3-49c3-9db8-099d39e910cc.png)

#### Secret Note:
![secret_hide](https://user-images.githubusercontent.com/68876594/161355733-8b5d0dc3-eebc-4f80-b401-1ab7ec9a3731.png)
![secret](https://user-images.githubusercontent.com/68876594/161355738-e6db0d45-8b20-42e9-bb31-69714d94c96a.png)

#### Wifi Note:
![wifi](https://user-images.githubusercontent.com/68876594/161355751-cadc6502-cc10-44c9-8858-cdacbb08ec35.png)
![qr_wifi](https://user-images.githubusercontent.com/68876594/161355754-f0c76418-15af-49d7-8577-9953f9b0bd07.png)

