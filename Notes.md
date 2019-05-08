# Recipe for using notes from OSM API

See [API docs](https://wiki.openstreetmap.org/wiki/API_v0.6#Map_Notes_API) specific to notes

You can try out going to [this sandbox page](https://labs.webgeodatavore.com/osm-auth/osm-request-dev.html)
were you will connect to https://master.apis.dev.openstreetmap.org (sandbox for editing tests) using [Oauth](https://wiki.openstreetmap.org/wiki/OAuth)

You need to click on "Login" button then provide the OpenStreetMap account user and password to allow Oauth connection (we supposed you already have one otherwise follow [this walkthrough](https://wiki.openstreetmap.org/wiki/OpenStreetMap_account)).

Open the console from your debugger and use the available instance of `OsmRequest` called `authOsmRequest` to make the various calls to OSM API. You will find illustrations for notes

```javascript
// Normally await should be wrapped in an async function but in debugger console, you can avoid it (exception to ease debugging)
mySearchResult = await authOsmRequest.fetchNotesSearch('spam', 'xml', 50);
console.log(mySearchResult);

myNewNote = await authOsmRequest.createNote(1.0, 13.5, 'Mycomment');

console.log(myNewNote[0]);

console.table('comments content for the created note', myNewNote[0].comments);

myNewNoteId = myNewNote[0].id;

console.log('id of created note', myNewNoteId);

noteClosed = await authOsmRequest.closeNote(myNewNoteId, 'End close note');

console.table('comments content for the closed note', noteClosed[0].comments);

noteReopened = await authOsmRequest.reopenNote(myNewNoteId, 'Reopen note');

console.table('comments content for the reopened note', noteReopened[0].comments);

// Add two comments
await authOsmRequest.commentNote(myNewNoteId, 'My first comment');
await authOsmRequest.commentNote(myNewNoteId, 'My second comment');

fetchNoteWithoutOperation = await authOsmRequest.fetchNote(myNewNote[0].id);

console.table('comments content for the fetched note', fetchNoteWithoutOperation[0].comments);
```