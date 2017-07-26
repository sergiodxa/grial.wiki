A Node.js framework for creating GraphQL API servers easily and without a lot of boilerplate.

## Why?
There's a lot of boilerplate code required to run a GraphQL API with Node.js, the server code it's almost always the same, create a server, load the resolvers and the schema and set the `/graphql` endpoint along with GraphiQL.

Grial allow you to only think about your business logic and API and is responsible for implementing the boilerplate code for you.

Grial also provide you with connectors you can use to consume many data sources easily.

## Table of content
- [Setup](https://github.com/sergiodxa/grial/wiki/Setup)
- [Folder Structure](https://github.com/sergiodxa/grial/wiki/Folder-Structure)
- Creating the API
  - [<s>Defining the schema</s>](https://github.com/sergiodxa/grial/wiki/Defining-the-shema)
  - [Creating a connector](https://github.com/sergiodxa/grial/wiki/Creating-a-connector)
    - [Using multi instances of a single connector](https://github.com/sergiodxa/grial/wiki/Creating-a-connector#using-multi-instances-of-a-single-connector)
  - [Creating a model](https://github.com/sergiodxa/grial/wiki/Creating-a-model)
    - [Testing](https://github.com/sergiodxa/grial/wiki/Creating-a-model#testing)
  - [Creating a resolver](https://github.com/sergiodxa/grial/wiki/Creating-a-resolver)
    - [Testing](https://github.com/sergiodxa/grial/wiki/Creating-a-resolver#testing)
- Customization
  - [<s>Custom config with `grial.config.js`</s>](https://github.com/sergiodxa/grial/wiki/Custom-config-with-grial.config.js)
  - [<s>Programmatically usage</s>](https://github.com/sergiodxa/grial/wiki/Programmatically-usage)
    - [<s>Integration with Next.js</s>](https://github.com/sergiodxa/grial/wiki/Integration-with-Next.js)
    - [<s>Integration with Express</s>](https://github.com/sergiodxa/grial/wiki/Integration-with-Express)
- Connectors
  - [Faker](https://github.com/sergiodxa/grial/tree/master/connector-faker)
  - [File System](https://github.com/sergiodxa/grial/tree/master/connector-fs)
  - [MongoDB](https://github.com/sergiodxa/grial/tree/master/connector-mongodb)
  - [Redis](https://github.com/sergiodxa/grial/tree/master/connector-redis)
  - [Rest](https://github.com/sergiodxa/grial/tree/master/connector-rest)
- Deployment
  - [Deploy to ZEIT Now](https://github.com/sergiodxa/grial/wiki/Deploy-to-ZEIT-Now)
    - [Configuration file](https://github.com/sergiodxa/grial/wiki/Deploy-to-ZEIT-Now#configuration-file)
    - [Deploy](https://github.com/sergiodxa/grial/wiki/Deploy-to-ZEIT-Now#deploy)