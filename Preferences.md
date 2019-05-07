# Complete recipe for using preferences API from OSM API

See [API docs](https://wiki.openstreetmap.org/wiki/API_v0.6#Preferences_of_the_logged-in_user) specific to preferences

You can try out going to [this sandbox page](https://labs.webgeodatavore.com/osm-auth/osm-request-dev.html)
were you will connect to https://master.apis.dev.openstreetmap.org (sandbox for editing tests) using [Oauth](https://wiki.openstreetmap.org/wiki/OAuth)

You need to click on "Login" button then provide the OpenStreetMap account user and password to allow Oauth connection (we supposed you already have one otherwise follow [this walkthrough](https://wiki.openstreetmap.org/wiki/OpenStreetMap_account)).

Open the console from your debugger and use the available instance of `OsmRequest` called `authOsmRequest` to make the various calls to OSM API. You will find illustrations for preferences


```javascript
// Normally await should be wrapped in an async function but in debugger console, you can avoid it (exception to ease debugging)
// Get user preferences (empty if not used)
await authOsmRequest.getUserPreferences()

// Set preferences from object
await authOsmRequest.setUserPreferences({mykey: "myvalue", anotherkey: "anothervalue"});

// Check again the keys
console.table((await authOsmRequest.getUserPreferences()).osm.preferences.map(element => element.preference)[0].map(preference => preference.$))

// Fail because 404 (key not present)
console.log(await authOsmRequest.getUserPreferenceByKey('another'));

// Get value for the existing key
console.log(await authOsmRequest.getUserPreferenceByKey('anotherkey'));

// Set value for a new key
await authOsmRequest.setUserPreferenceByKey('alternatekey', 'alternatevalue');

// Check again the keys
console.table((await authOsmRequest.getUserPreferences()).osm.preferences.map(element => element.preference)[0].map(preference => preference.$))

// Delete preference
await authOsmRequest.deleteUserPreference('another');

// Check again the keys
console.table((await authOsmRequest.getUserPreferences()).osm.preferences.map(element => element.preference)[0].map(preference => preference.$))

// Delete all preferences from an empty object
await authOsmRequest.setUserPreferences({});

// Check again preferences
await authOsmRequest.getUserPreferences()
```