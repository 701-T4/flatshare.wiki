### Authors
Louis Chuo

Darpan Kapadia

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


### Front-End
* Add notes page to private router
* When a user creates a new note, a Modal will appear. This modal contains:
    * An input to enter the header for the note
    * List boxes are used to select the type of note to create. Based on what type of note
      is selected, it will show the corresponding inputs for that type.


### Images