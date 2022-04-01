### Authors
Samuel Liu <br/>
Samantha Jermyn <br/>
Hazel Williams <br/>
Sherman Chin <br/>

### Description:

This page allows users to log maintenance issues. Note that it does Not send these to an external party, it simply allows flatmates to keep track of who has sent maintenance requests to the landlord or relevant parties. A use example could be the window is broken, Flatmate A checks Flatshare and sees that Flatmate B has left an entry documenting them contacting the landlord. So Flatmate A knows they don't have to contact the landlord.

### Specification
* Users can create Issues
   * Issues have a title and a description
   * Issues have a logged date
   * Issues have the user it was logged by and the house they belong to
   * Issues can have an uploaded image
* Users can mark Issues as resolved
* Users can delete Issues
* Users can edit Issue title, description, and image

### Back-End
* Create new Issues with the format:
   * name
   * description
   * house
   * logger
   * loggedDate
   * resolved
   * image
* Add endpoints:
   * GET /house/issues
       * Returns all active issues in the house
   * POST /house/issues
       * Creates new issue
   * PUT /house/issues/{id}
       * Edits an existing issue
       * Ensures requestor is the person who logged the issue
       * Can only change name and description and the image
   * PUT /house/issues/{id}/resolve
       * Marks the issue as resolved
   * GET /house/issues/{id}
       * Returns the issue with the associated id
   * DELETE /house/issues/{id}
       * Deletes the issue
       * Ensures requestor is the person who logged the issue 

### Front-End
* Add a new PRIVATE page - /issues.
* Add to private page router.
* Dashboard: issue splitting card to navigate to issue splitting page.
* Should list issues:
    * Bills ordered first by not paid, then paid after.
    * Then ordered by the due date (most urgent at top).
    * This card should show the issues name and logged date.
* People can click an issue to open a details page.
    * This page should be on /issues/{id} - to implement this and for getting path params, look at the react router.
    * There the user can upload proof (pdf or image).
    * Generate a uuidv4 string (npm uuid), name the file that, send the generated link to the backend, and display a link to the image.
    * The details page should also name the issue, show description, logged date and user that created it
    * The OWNER of the task should be able to edit parameters, such as the description, name.
* Go back to the dashboard button.
* At the top of the page there should be an option to create a new issue
   * This can be modal:
       * Issue name.
       * Description.
* Also ensure a go back to dashboard option at the top that navigates back to the dashboard.

### Images

#### Dashboard Maintenance card:
![image](https://user-images.githubusercontent.com/28725774/160963523-92726c29-3dc6-461d-9195-fc86a651b086.png)

#### Issues Page:
![image](https://user-images.githubusercontent.com/90881342/161351579-092ff1c0-6c67-4816-9d32-7598f8d5d500.png)

#### Issue Detail Page:
![image](https://user-images.githubusercontent.com/90881342/161351684-c4e4957e-f350-496a-997d-ef53aad77dc9.png)

