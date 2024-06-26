Basic setup 

* Setup a new GitHub repo
* Clone locally 
* Open folder in IntelliJ

* Make the following folder structure 
```
<root>
  portals
    admin
    customer
  server
```

Setup the portals 

* cd into each portal and run `npm create vite@latest ./ -- --template react-ts`
* run `npm install`
* Add a run config for each portal (npm run dev)

Setup the server 

* Setup new project in Firebase console
* Enable cloud functions in the portal (need to setup billing) 

* run `npm install -g firebase-tools`
* cd into server
* run `firebase login`
