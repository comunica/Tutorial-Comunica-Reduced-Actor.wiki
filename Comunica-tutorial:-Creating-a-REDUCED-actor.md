## DEPRECATED: This guide has been replaced with several [getting started with modification guides](https://comunica.dev/docs/modify/getting_started/)

This is a tutorial on [Comunica](https://github.com/comunica/comunica)
in which a new actor is created that (naively) implements the
[SPARQL REDUCED](https://www.w3.org/TR/sparql11-query/#sparqlReduced) operator.

This tutorial focuses on the case where you want to develop your actor
externally outside of the Comunica repository.
If you want to contribute an actor to the Comunica repository,
please refer to the tutorial on
[Developing a feature for Comunica](https://comunica.readthedocs.io/en/latest/tutorials/feature-comunica/).

## Requirements

You will need the following to follow this tutorial:

* [git](https://git-scm.com/)
* [Node.js](https://nodejs.org/en/) (version 8.0 or higher)
* Any kind of editor that be used to edit JavaScript files.

## Steps

This tutorial is based on a git repository
in which all steps are separate git _tags_.
This means that every step of the tutorial can be checked out,
so that you can start this tutorial from any step,
and any step can be skipped.

1. [Initialize the project](#1-initialize-the-project)
2. [Initialize a REDUCED actor](#2-initialize-a-reduced-actor)
3. [Configure the actor](#3-configure-the-actor)
4. [Configuring logging for debugging](#4-configuring-logging-for-debugging)
5. [Implementing REDUCED](#5-implementing-reduced)

### 1. Initialize the project

To start the project, clone the following repository and check out the first step.

```bash
$ git clone https://github.com/comunica/Tutorial-Comunica-Reduced-Actor
$ cd Tutorial-Comunica-Reduced-Actor
$ git checkout tutorial-step/1
```

This will initialize a project that instantiates a Comunica engine,
and executes a very simple query in the `run.js` script.

Before you can execute this script,
you first have to make sure that all Node dependencies are installed.
You can install these dependencies by doing the following:

```bash
$ npm install
```

If all goes well, you should be able to run the script by executing the following:

```bash
$ node run.js
```

This should output something like:

```
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Belgium
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Liège_(province)
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Portello_(district_of_Milan)
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Belgium
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Cologne
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Copenhagen
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Denmark
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/England
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Forest,_Belgium
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/France
```

### 2. Initialize a REDUCED actor

(_Optional: skip this step by executing `git checkout tutorial-step/2`_)

In this part, we are going to create a new actor,
without actually implementing it yet.

#### 2.1. Preparing the JavaScript implementation

First, let's start by creating a JavaScript file `lib/ActorQueryOperationMyReduced.js`,
in which we will later add our REDUCED implementation.

For now, you can insert the following into this file:

```javascript
const { ActorQueryOperationTypedMediated } = require('@comunica/bus-query-operation');

/**
 * A naive comunica Reduced Query Operation Actor.
 */
class ActorQueryOperationMyReduced extends ActorQueryOperationTypedMediated {

  constructor(args) {
    super(args, 'reduced');
  }

  async testOperation(pattern, context) {
    return true;
  }

  async runOperation(pattern, context) {
    console.log('Hello world!');
    return null; // TODO: implement me
  }
}

module.exports = ActorQueryOperationMyReduced;
```

In most cases, you will be implementing actors for query operations,
so you can extend from the `ActorQueryOperationTypedMediated` for this,
which abstracts away many of the commonly required tasks for operators.
This class requires you to override two methods: `testOperation` and `runOperation`.
We will come back to these later.

After that, we have to make sure that this actor is exposed to users of our package.
For this, create an `index.js` file in the root of your package with the following contents:

```javascript
module.exports = {
  ActorQueryOperationMyReduced: require('./lib/ActorQueryOperationMyReduced')
};
```

#### 2.2. Describing our module and component

In order to make our new actor wireable within the Comunica framework,
we have to provide a semantic description of our actor,
so that it can be _discovered_ and _instantiated_.
We do this by creating a _module_, and adding a _component_ to it, which corresponds to our actor.

For this, we will create two files:
`components/components.jsonld` and `components/Actor/QueryOperation/MyReduced.jsonld`.
`components/components.jsonld` is a file that describes our _module_
and links to its _components_, that corresponds to this package.
`components/Actor/QueryOperation/MyReduced.jsonld` is a file that describes
the _component_ that corresponds to our created JavaScript file.

In most cases, these files will look really similar.
Below, we will list the important parts to take into account.
For this tutorial, you can insert the following contents:

`components/components.jsonld`:
```json
{
  "@context": "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/master/components/context.jsonld",
  "@id": "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/",
  "@type": "Module",
  "requireName": "tutorial-comunica-actor-reduced",
  "import": [
    "my-components:Actor/QueryOperation/MyReduced.jsonld"
  ]
}
```

Important parts:
* `@id` must be a unique identifier for your module. If your package will be public on npm, you can use the URL template `https://linkedsoftwaredependencies.org/bundles/npm/<package-name>`.
* `requireName` must be the name of your package, as defined in the `package.json` file.
* `import` contains links to all components, like the one we define hereafter.

_(Documentation on modules: https://componentsjs.readthedocs.io/en/latest/configuration/modules/)_

`components/Actor/QueryOperation/MyReduced.jsonld`:
```json
{
  "@context": [
    "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/master/components/context.jsonld",
    "https://linkedsoftwaredependencies.org/bundles/npm/@comunica/bus-query-operation/^1.0.0/components/context.jsonld"
  ],
  "@id": "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/",
  "components": [
    {
      "@id": "my-components:ActorQueryOperationMyReduced.jsonld",
      "@type": "Class",
      "extends": "cbqo:Actor/QueryOperationTypedMediated",
      "requireElement": "ActorQueryOperationMyReduced",
      "comment": "My custom REDUCED actor.",
      "constructorArguments": [
        {
          "extends": "cbqo:Actor/QueryOperationTypedMediated/constructorArgumentsObject"
        }
      ]
    }
  ]
}
```

Important parts:
* `@id` is the identifier of the module.
* `components` contains all components of this module. In this case our REDUCED actor.
* When you are creating operator actors, you will almost always need to extend from the base class `cbqo:Actor/QueryOperationTypedMediated`,
which will ensure that the proper mediators will be instantiated.
* `constructorArguments` offers a way to map JSON-LD arguments to the JavaScript constructor of a class. In most cases you can just make it extend from `cbqo:Actor/QueryOperationTypedMediated/constructorArgumentsObject`. We will adjust this later when we will add a parameter that must be passed to the constructor.

_(Documentation on components: https://componentsjs.readthedocs.io/en/latest/configuration/components/general/)_

Next, in order to make it easier to use our actor in the next step,
we are going to add a couple of JSON-LD context shortcuts in `components/context.jsonld`:

```json
...
      "my-components": "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/master/components/",

      "ActorQueryOperationMyReduced": "my-components:ActorQueryOperationMyReduced.jsonld"
...
```

The final step of creating our module,
is to declare it in our `package.json` file.
For this, add the following lines to this file:

```json
...
  "lsd:module": "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/",
  "lsd:components": "components/components.jsonld",
...
```

This will make it so that the dependency injection framework will be able to
identify the module by its URL,
and have a link to its components file.

_(Documentation on package.json contents: https://componentsjs.readthedocs.io/en/latest/getting_started/basics/exposing_components/)_

### 3. Configure the actor

(_Optional: skip this step by executing `git checkout tutorial-step/3`_)

In this step, we are going to adjust our configuration so that our REDUCED actor can be used.

To do this, we first have to import our context into `config/sparql-queryoperators.json`,
so that our actor can be imported.
Do this by adding the following context entry:
```json
{
...
  "@context": [
    ...,
    "https://raw.githubusercontent.com/comunica/Tutorial-Comunica-Reduced-Actor/master/components/context.jsonld"
  ]
...
}
```

Next, we can add our REDUCED actor to this file as follows:

```json
{
  ...
  "actors": [
    ...
    {
      "@id": "my-config:sparql-queryoperators.json#myReducedQueryOperator",
      "@type": "ActorQueryOperationMyReduced",
      "cbqo:mediatorQueryOperation": { "@id": "config-sets:sparql-queryoperators.json#mediatorQueryOperation" }
    }
  ]
}
```

The `cbqo:mediatorQueryOperation` parameter is used in most query operators,
and is needed for allowing this actor to execute nested query operations.

_(Documentation on semantic configurations: https://componentsjs.readthedocs.io/en/latest/configuration/configurations/semantic/)_

Finally, let's change our query in `run.js` by adding the `REDUCED` keyword after our `SELECT`.

When you now execute `run.js`, you should see the following output:

```
$ node run.js
Hello world!
(node:87111) UnhandledPromiseRejectionWarning: TypeError: Cannot read property 'metadata' of null
    at ActorQueryOperationMyReduced.run (/Users/rtaelman/Documents/UGent/nosync/tutorial-comunica-actor-reduced/node_modules/@comunica/bus-query-operation/lib/ActorQueryOperationTyped.js:29:20)
(node:87111) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). (rejection id: 58)
(node:87111) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
```

Note that this gives an error, because we have not implemented the actor properly (yet).

### 4. Configuring logging for debugging

(_Optional: skip this step by executing `git checkout tutorial-step/4`_)

Before we will implement our actor,
we are first going to look into using the logger,
so that we can debug our actor a bit better in the next step.

#### 4.1. Configuring a logger

Comunica provides several loggers by default,
one of them is [`@comunica/logger-pretty`],
which logs to the console.

Loggers are configured in Comunica's init actor.
So we have to override the Comunica init actor with a different logger.
For this, we will copy the contents of Comunica's [`sparql-init.json`](https://github.com/comunica/comunica/blob/021daadff3319e1104545082a7d25addafaea1ba/packages/actor-init-sparql/config/sets/sparql-init.json)
locally to `config/sparql-init.json`.

Next, we will import the logger by adding `"https://linkedsoftwaredependencies.org/bundles/npm/@comunica/logger-pretty/^1.0.0/components/context.jsonld"` to the contexts in `config/sparql-init.json`.
After this, we can instantiate the logger by adding the following:
```json
{
...
  "actors": [
    {
      "@id": "urn:comunica:sparqlinit",
      ...
      "cais:logger": {
        "@id": "my-config:sparql-init.json#myLogger",
        "@type": "LoggerPretty",
        "clp:Logger/Pretty#level": "debug"
      }
    }
  ]
}
```

Note that the `clp:Logger/Pretty#level` parameter sets the logging level,
which can be either one of the following:

* `fatal`
* `error`
* `warn`
* `info`
* `debug`
* `trace`

Next, in order to actually use our custom SPARQL init actor,
we will have to change the following line in our `config/config.json` file:

```
{
  ...
  "import": [
    ...
-   "files-cais:config/sets/sparql-init.json",
+   "my-config:sparql-init.json",
    ...
  ]
}
```

#### 4.2. Calling a logger

Next, you can replace our `console.log` inside `lib/ActorQueryOperationMyReduced.js`
by the following logger call:

```javascript
// Get the logger for debugging
const logger = context.get('@comunica/core:log');

// Log on 'debug' level, with a message and optional JSON data
logger.debug('Hello world!', { some: 'data' });
```

If you now execute `run.js`, you should see something similar to following output:

```
$ node run.js
[2019-01-18T12:27:24.562Z]  DEBUG: Hello world! { some: 'data' }
(node:87444) UnhandledPromiseRejectionWarning: TypeError: Cannot read property 'metadata' of null
    at ActorQueryOperationMyReduced.run (/Users/rtaelman/Documents/UGent/nosync/tutorial-comunica-actor-reduced/node_modules/@comunica/bus-query-operation/lib/ActorQueryOperationTyped.js:29:20)
(node:87444) UnhandledPromiseRejectionWarning: Unhandled promise rejection. This error originated either by throwing inside of an async function without a catch block, or by rejecting a promise which was not handled with .catch(). (rejection id: 58)
(node:87444) [DEP0018] DeprecationWarning: Unhandled promise rejections are deprecated. In the future, promise rejections that are not handled will terminate the Node.js process with a non-zero exit code.
```

We will resolve the error in the next step.

### 5. Implementing REDUCED

(_Optional: skip this step by executing `git checkout tutorial-step/5`_)

In this final part, we are going to actually implement the REDUCED actor.
There are many different possible solutions to this.
For this tutorial, we will maintain (naive) a cache object of a certain size,
and randomly remove entries when the cache becomes too big.

#### 5.1. Evaluating the sub-operator

The first step of implementing the REDUCED actor,
requires first evaluating the sub-operation that this REDUCED operation exists over.

In our example, 
`REDUCED` is applied over the following BGP:
```
?s ?p <http://dbpedia.org/resource/Belgium>.
?s ?p ?o.
```

As such, we first have to evaluate this BGP first.

This sub-operation is stored in the `input` field of our `pattern`.
By using the query operation mediator (`this.mediatorQueryOperation`),
we can evaluate this sub-operation.
The sub-operator can be evaluated by the mediator as follows:
```javascript
// Delegate resolving the input operation to the mediator.
const output = await this.mediatorQueryOperation.mediate({ operation: pattern.input, context });
```

For now, let's make our actor not crash anymore,
and simply pipe the evaluated sub-operator directly to the output.
We can do this by returning the following bindings stream, metadata and variables directly, at the end of the `runOperation` method.

```javascript
return { type: 'bindings', bindingsStream: output.bindingsStream, metadata: output.metadata, variables: output.variables };
```

If you now try to execute the query, you should see as output something similar to this:

```
$ node run.js
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Belgium
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Liège_(province)
S: http://dbpedia.org/resource/Alfa_Romeo_1900; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Portello_(district_of_Milan)
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Belgium
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Cologne
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Copenhagen
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Denmark
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/England
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/Forest,_Belgium
S: http://dbpedia.org/resource/Citroën_Traction_Avant; P: http://dbpedia.org/ontology/assembly; O: http://dbpedia.org/resource/France
```

#### 5.3. Adding duplicates in our query result

The query we are current using already produces unique results,
which means that our `REDUCED` implementation will not have any effect.
Let's solve this by making the query a bit more interesting,
and letting it produce duplicate results.

Follow your SPARQL query with the following:

`run.js`:
```sparql
SELECT REDUCED * {
    {
        SELECT * {
            SELECT * {
                ?s ?p <http://dbpedia.org/resource/Belgium>.
                ?s ?p ?o.
            } LIMIT 10
        } ORDER BY ?s
    } UNION {
        SELECT * {
            SELECT * {
                ?s ?p <http://dbpedia.org/resource/Belgium>.
                ?s ?p ?o.
            } LIMIT 10
        } ORDER BY ?o
    }
}
```

As you will see, duplicate query results will be returned now when running `node run.js`.

#### 5.3. Implementing the cache

In this step, let's filter our `bindingsStream` using a cache object.
One simple way of doing this is as follows:

```javascript
// Filter duplicates
const cache = {};
const bindingsStream = output.bindingsStream.filter((binding) => {
  const hash = JSON.stringify(binding.toObject());
  if (!cache[hash]) {
    // The bindings do not exist yet in the cache,
    // so let's add it.
    logger.debug('Cache miss', { hash });

    // Mark the hash in the cache
    cache[hash] = true;
    return true;
  } else {
    // The bindings already exist in the cache,
    // so we filter it out.
    logger.debug('Cache hit', { hash });
    return false;
  }
});
```

Be sure to `return` our new `bindingsStream` instead of `output.bindingsStream`:

```javascript
return { type: 'bindings', bindingsStream, metadata: output.metadata, variables: output.variables };
```

#### 5.4. Limiting the cache size

One of the properties of the REDUCED operator,
is that it does not make any guarantees of uniqueness.

This means that we can implement some safe-guards to ensure
that our engine does not run out of memory for large query results.

We can do this by for example removing a cache entry at random,
every time a new entry is added.
So we have to add the following code in the _cache miss_ block, right before our return statement:

```javascript
// Clear a random cache entry if the cache becomes too big
const currentCacheSize = Object.keys(cache).length;
if (currentCacheSize > 100) {
  const removeHash = Object.keys(cache)[Math.floor(Math.random() * currentCacheSize)];
  logger.debug('Cache eviction', { removeHash });
  delete cache[removeHash];
}
```

#### 5.5. Parameterizing the cache size

In the last step, we hardcoded our cache size to 100 entries.
In this step, we are going to make this cache size more dynamic,
by allowing it to be changed in the config file.

To do this, we first have to add a `cacheSize` parameter to our actor component
in `components/Actor/QueryOperation/MyReduced.jsonld`, by adding the following:

```json
{
  ...
  "components": [
    {
      ...
      "parameters": [
        {
          "@id": "my-components:ActorQueryOperationMyReduced.jsonld#cacheSize",
          "default": 100,
          "unique": true,
          "range": "xsd:integer"
        }
      ],
      ...
    }
  ]
}
```

This will add a `cacheSize` (unique) integer parameter with default value 100.

In order to insert the parameter's value to the constructor of our actor,
we have to map using the `constructorArguments`:

```json
{
  ...
  "components": [
    {
      ...
      "constructorArguments": [
        {
          "extends": "cbqo:Actor/QueryOperationTypedMediated/constructorArgumentsObject",
          "fields": [
            {
              "keyRaw": "cacheSize",
              "value": "my-components:ActorQueryOperationMyReduced.jsonld#cacheSize"
            }
          ]
        }
    }
  ]
}
```

Next, to simplify the usage of our new parameter,
we add the following shortcut to our parameter's IRI in our JSON-LD context `components/context.jsonld`:

```json
...
      "cacheSize": "my-components:ActorQueryOperationMyReduced.jsonld#cacheSize"
...
```

Now, the constructor in `lib/ActorQueryOperationMyReduced.js` will receive
a `cacheSize` field via the `args` object in its constructor.
We can save it to the instance as follows:

```javascript
...
constructor(args) {
  ...
  this.cacheSize = args.cacheSize;
}
...
```

Now, we can change our hardcoded cacheSize value of `100` to `this.cacheSize` instead.

Finally, we can change the `cacheSize` parameter value (to `1` for example) in `config/sparql-queryoperators.json`:
```json
{
  ...
  {
    "@id": "my-config:sparql-queryoperators.json#myReducedQueryOperator",
    ...
    "cacheSize": 1
  }
}
```

Feel free to play around with this parameter value,
and see the effects when you execute `node run.js`
