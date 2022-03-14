# Deployment Setup
This page contains instructions on how we set up our continuous development.

## Accounts Needed

> If you have setup authentication already, you will already have a firestore account

To keep it free we used the following services:
 - [Heroku](https://heroku.com) for the front-end
 - [Firestore Hosting](https://firebase.google.com/products/hosting) for the back-end
 - [MongoDB Atlas](https://www.mongodb.com/) for the back-end

You will need an account on all these services

## Github Environment
![image](https://user-images.githubusercontent.com/7777317/158107918-76359a79-d18f-461e-aa8e-3293a358b1cd.png)
In repo settings create an environment called production. You can add protection rules here if you wish.
During the setup of the services we will add secrets here so keep this page open.

## Frontend Deployment
1. On your heroku dashboard click <kbd><a href="https://dashboard.heroku.com/new-app?org=personal-apps">New App</a></kbd>
2. Name the app and choose a region. Click <kbd>Create App</kbd>
3. Click <kbd>Settings</kbd> -> <kbd>Add Buildpack</kbd> -> <kbd>NodeJS</kbd> -> <kbd>Save</kbd>
4. Note down the URL in the `Domains` section of this page. 
    1. Add this to an environment secret called `REACT_APP_ENDPOINT`.
    2. You will also want to modify the deployment workflow to update the url.
5. Go to the [application account settings](https://dashboard.heroku.com/account/applications)
6. Click <kbd>Create Authorisation</kbd>. A good description would be "github deployment".
7. Copy the `Authorization Token` into an environment secret called `HEROKU_API_KEY`
8. Replace the email for the heroku deploy step in `.github/workflows/deploy.yml` with your own

## Backend Deployment
### Database
1. Create a new shared (free) cluster. It can be in any region with any provider
2. Add a user with a strong **password** with the access roles `readWrite@prod` or similar. Note down the password
3. In <kbd>Network Access</kbd>, click <kbd>Add IP Address</kbd> and <kbd>Allow Access From Anywhere</kbd>
4. You can now click on <kbd>Database</kbd> -> <kbd>Connect</kbd> -> <kbd>Connect your Application</kbd> -> <kbd>Password</kbd> to get a connection string
5. Replace the username and password in the connection string and add it to an environment secret called `DATABASE_URI`

### Firestore
1. In your firestore project (in the console) click on the settings icon next to <kbd>Project Overview</kbd> and then click <kbd>Project settings</kbd> -> <kbd>Service accounts</kbd>.
2. Click <kbd>Generate new private key</kbd> and save the JSON file
3. Copy the JSON text into an environment secret named `FIREBASE_SERVICE_ACCOUNT`
4. You will probably also need to modify `/packages/frontend/.firebaserc` and the deploy step in `.github/workflows/deploy.yml` to your project id