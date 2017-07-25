You may want to use the same connector multiple times, maybe you have 2 MongoDB databases or you want to fetch data from many REST APIs. If that's your case you can create a custom connector who work as a proxy for the Grial provided connectors.

This proxy connector receive your own custom environment variables and pass them as the required to the real connector.

```js
exports.pokeapi = function({ POKEAPI_ENDPOINT }) {
  return require('@grial/connector-rest')({ REST_ENDPOINT: POKEAPI_ENDPOINT })
}

exports.swapi = function({ SWAPI_ENDPOINT }) {
  return require('@grial/connector-rest')({ REST_ENDPOINT: SWAPI_ENDPOINT })
}
```

That way the real connector receive the required variable but you can use a custom one with a any name.