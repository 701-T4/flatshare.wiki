### Extract JWT for endpoint debugging 
1. start the app from root. `yarn run start:dev`

2. Log in at [http://localhost:3000/auth](http://localhost:3000/auth)

3. After logging in, press `f12` or `Ctrl +Shift + I`/ `Cmd + Shift + I` to open the Developer Tools.

4. Go to `Application`, then `firebaseLocalStorage` and copy the value of the entire `accessToken`. Verify the jwt at [https://jwt.io/](https://jwt.io/) if needed
![image](https://user-images.githubusercontent.com/65271856/158518697-b14980f4-617d-4650-b697-168231d91cfd.png)

5. Go to swagger [http://localhost:4200/api/](http://localhost:4200/api/) and paste the value into the Value field.
![image](https://user-images.githubusercontent.com/65271856/158518929-ca8a129b-46fd-4622-ba72-03daa17a96a0.png)

6. Test on any endpoint that requires authentication to see if the JWT functions correctly.