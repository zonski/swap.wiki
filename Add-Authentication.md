Add an Auth provider

* Open the firebase console and go to Build -> Authentication 
* Add email / password auth provider

Create the "app" 

* Maybe this should be done earlier - only realised it was needed here to get the config settings out of it. 

Setup the React App 

* In each app run `npm install firebase`
* Copy in the code from swap/apps/admin/util/auth
* Add a .env file in root of the portal code: 
```
VITE_FIREBASE_API_KEY=*******
VITE_FIREBASE_AUTH_DOMAIN=*******
VITE_FIREBASE_PROJECT_ID=*******
VITE_FIREBASE_STORAGE_BUCKET=*******
VITE_FIREBASE_MESSAGE_SENDER_ID=*******
VITE_FIREBASE_APP_ID=*******
VITE_FIREBASE_MEASUREMENT_ID=*******
```
* Update the values above by copying the settings out of your "App" (in the dashboard of the  
* Add the `AuthGuard` component around any components you want to protect (generally near the top of the tree to secure the whole site)

