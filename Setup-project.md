Basic setup 

* Setup a new GitHub repo
* Clone locally 
* Open folder in IntelliJ

* Make the following folder structure 
```
<root>
  apps
    admin
    customer
```

Setup the portals 

* cd into each app and run `npm create vite@latest ./ -- --template react-ts`
* run `npm install`
* Add a run config for each portal (npm run dev)

Setup Firebase project in console

* Open firebase web console and login
* Create a new project 
* Upgrade billing 
* Create db/store 
** Data 

Initialise firebase in codebase

* run `npm install -g firebase-tools`
* run `firebase login`
* cd to root of project
* run `firebase init`, tick yes to: 
** Functions
** Hosting
** Emulators
** Data Connect 
* Use existing project and pick your project from the list 
* Use Typescript and choose Y to eslint
* Install dependencies 