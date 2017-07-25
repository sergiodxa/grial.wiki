The connectors are just async functions which receives all the environment variables and return a new data source connection. Your connection can be whatever it help your interact with data.

```js
async function connector(env) {
  return {
    hello() {
      return 'hello world!'
    }
  }
}

module.exports = connector;
```

That's a really simple connector, as you can see it receive the environment variables as an argument and it return a object. Then you can use that object inside your models to get that piece of data.

Your connectors can be generic or specific to some server. Eg. you can have a [Sequelize](http://docs.sequelizejs.com/) connector for any kind of relational database or your can have a [PostgreSQL](https://www.npmjs.com/package/pg) specific connector.