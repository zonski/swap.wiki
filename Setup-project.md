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
  * Data Connect is currently in private demo - need to apply for that to use it (which takes a while), otherwise skip the Data Connect steps below 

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

* Run `firebase deploy` to get the initial setup happening (you can't add additional sites until you do this) 

Create an additional site for the admin portal in the Firebase console

* Click `Add another site` (down the bottom - not obvious) 
* Use a name like myproj-admin (replace myproj with your project name) 

Edit firebase settings to handle multiple sites 

* Edit `firebase.json` hosting entry to be an array. Add a target of `customer` to the existing entry and duplicate the entry for `admin`. It should look like this: 

```
"hosting": [
  {
    "target": "customer",
    "public": "apps/customer/dist",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  },
  {
    "target": "admin",
    "public": "apps/admin/dist",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ],
    "rewrites": [
      {
        "source": "**",
        "destination": "/index.html"
      }
    ]
  }
],
```

Setup the firebase hosting targets for each app
* `firebase target:apply hosting customer default-site-id` (get `default-site-id` out of Firebase console
* `firebase target:apply hosting admin myproj-admin` (this is the ID of your admin app, which you entered above)

* Deploy again using `firebase deploy --only hosting` and now two sites will be published (customer and admin) 

Add to root .gitignore 

```
.idea/
```

Edit the eslint settings for the functions to be more pragmatic

```
rules: {
  ...
  "max-len": ["error", {"code": 120}],
}
```