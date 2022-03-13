Implementation due 18 March 2022

# Authors
Jackson Chadfield  
Fraser McCallum

Editor/Translator: Kayla Aylward  

## Specification
* Users can add notes (essentially key-value pairs)
* Users can select for the values to either secret or visible (secret can just mean the text becomes '●●●●●')
* Users can delete notes
* There should be a card-like component essentially warning users that very secret information (i.e. important passwords) should not be stored on here.
* Should only be visible by people in the flat

## Back-End Specificiation
* Introduce new “notes” table with the following structure:
  * name
  * value
  * type (enum with ‘plain’, ‘secret’, ‘wifi’)
* Add the following endpoints:
  * GET /house/notes
    * Returns all notes in the house
  * POST /house/notes
    * Create a new note
  * DELETE /house/note/{id}
    * Delete a note
  * PUT /house/note/{id}
    * Update a note

## Front-End Specification
* Add a new PRIVATE page in AUTHENTICATED ROUTES - /notes
* Design up to you, basically just a list of notes with names that can be opened to a wider description
  * Suggestion: maybe a grid of post-it note type squares that show a name, that can be clicked on to open up a modal.
* Modal contains detailed information about the note:
  * Different notes have different types, so you will need to render a different component based on the type given.
  * “Plain” for presenting a plain note.
  * “Secret” for presenting the note but with password-style text that can be displayed by pushing a button.
  * “Wifi” would be the same as secret, but add a button that displays a QR code of the password.
  * Top of modal should have an edit option that makes the fields editable.
  * Anyone in the house can edit these values.
* Top of the page to contain a “return to dashboard” button and a create new note option:
  * Create a note will need:
    * Name
    * Type (normal, secret, wifi)
    * Description
  * For secret types, a disclaimer should be shown that secrets aren’t stored securely, so the users is aware that they are disclosing all information on the document publically.