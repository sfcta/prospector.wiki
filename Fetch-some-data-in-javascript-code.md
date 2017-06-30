Modern javascript has a neat function `fetch` which uses [[promises]] to do its work in the background, and then continue when the background process is complete.

Every function which supports `promise` always has a `.then()` function, which itself is a promise, so can call its own `.then()` function, and so on.

Here, we fetch the CMP auto speeds for a specific year, then parse the JSON response, and then run a function on the parsed data:

```javascript
function colorByLOS(personJson, year) {
  const url = api_server + 'cmp_auto_speeds?year=eq.' + year;

  fetch(url)
  .then((resp) => resp.json())
  .then(function(data) {
    for (let segment in data) {
      // ... do stuff here
    }
  })
  .catch(function(error) {
    console.log(error);
  });
}
```

Note that after the last `.then` you need a `.catch()` to capture any errors.
