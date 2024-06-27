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
  * Data 

Initialise firebase in codebase

* run `npm install -g firebase-tools`
* run `firebase login`
* cd to root of project
* run `firebase init`, tick yes to: 
  * Functions
  * Hosting
  * Emulators
  * Data Connect 
* Use existing project and pick your project from the list 
* Use Typescript and choose Y to eslint
* Install dependencies 
* For public directory enter `apps/customer/dist`
* Choose Y to configure as SPA 
* Choose Y to setup auto deploys with GitHub
* Choose N to overriding exsting file (if you have previously run a build, otherwise Y and it will be created later) 
* Login with GitHub when prompted then back in the command prompt choose your projects repo (grant access if needed)
* Choose Y to setup the worflow to run a build script (leave default build script) 
* Choose Y to auto deploy when PR is merged (review how this actually works) 
* Under emulators choose
  * Authentication  
  * Functions
  * Hosting
  * Data Connect 
* Default ports for all emulators, including Emulator UI
* For the postgres local connection string for the emulator use `postgresql://projname:projname@localhost/projname` (replace projname with your project's name). You may need to first create the user (with password) and database all set to projname.
