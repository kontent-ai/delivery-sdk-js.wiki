# JavaScript SDK documentation

[![npm version](https://badge.fury.io/js/kentico-cloud-delivery-typescript-sdk.svg)](https://www.npmjs.com/package/kentico-cloud-delivery-typescript-sdk)
[![Build Status](https://api.travis-ci.org/Enngage/KenticoCloudDeliveryTypeScriptSDK.svg?branch=master)](https://travis-ci.org/Enngage/KenticoCloudDeliveryTypeScriptSDK)
[![npm](https://img.shields.io/npm/dt/kentico-cloud-delivery-typescript-sdk.svg)](https://www.npmjs.com/package/kentico-cloud-delivery-typescript-sdk)
[![Forums](https://img.shields.io/badge/chat-on%20forums-orange.svg)](https://forums.kenticocloud.com)
[![Coverage Status](https://coveralls.io/repos/github/Enngage/KenticoCloudDeliveryTypeScriptSDK/badge.svg?branch=master)](https://coveralls.io/github/Enngage/KenticoCloudDeliveryTypeScriptSDK?branch=master)
[![Known Vulnerabilities](https://snyk.io/test/github/enngage/kenticoclouddeliverytypescriptsdk/badge.svg)](https://snyk.io/test/github/enngage/kenticoclouddeliverytypescriptsdk)

A client library for retrieving content from [Kentico Cloud](https://kenticocloud.com/) that supports JavaScript and TypeScript.

## Installation

```
npm i kentico-cloud-delivery-typescript-sdk --save
```

### Quick start with JavaScript (CommonJS)

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

/**
 * This is optional, but it is considered a best practice to define your models
 * so you can leverage intellisense and so that you can extend your models with 
 * additional methods.
 */
class Movie extends KenticoCloud.ContentItem {
    constructor() {
        super();
    }
}

/**
 * Type resolvers make sure instance of the proper class is created for your content types.
 * If you don't use any custom classes, return an empty array
 */
var typeResolvers = [
    new KenticoCloud.TypeResolver('movie', () => new Movie()),
];

/**
 * Delivery client configuration object
 */
var config = new KenticoCloud.DeliveryClientConfig(projectId, typeResolvers);

/**
 * Create new instance of Delivery Client
 */
var deliveryClient = new KenticoCloud.DeliveryClient(config);

/**
 * Fetch all items of 'movie' type and given parameters from Kentico Cloud.
 * Important note: SDK will convert items to your type if you registered it. For example,
 * in this case the objects will be of 'Movie' type we defined above. 
 * If you don't use custom models, 'ContentItem' object instances will be returned.
 */
deliveryClient.items()
    .type('movie')
    .get()
    .subscribe(response => console.log(response));
```

## API Documentation

### Getting data (Observable)

To get multiple content items, use the `items` method. You can specify the content type with the `type` method:

```javascript
deliveryClient.items()
  .type('movie')
  .get()
  .subscribe(response => console.log(response));

deliveryClient.item('warrior')
  .get()
  .subscribe(response => console.log(response));

```

### Getting data (Promise)

Get methods return rxjs [Observable](http://reactivex.io/rxjs/manual/overview.html#introduction) which is more powerful than a Promise (they are easily cancellable, repeatable...), but you might want to use `Promises` instead depending on your scenario & application. Luckily, converting an `Observable` to a `Promise` is very easy with [toPromise()](http://reactivex.io/rxjs/class/es6/Observable.js~Observable.html#instance-method-toPromise) method. Or you can use the built-in `getPromise` method which is a shortcut for the above.

```javascript
deliveryClient.item('warrior')
  .get()
  .toPromise()
    .then(response => console.log(response))
    .catch(err => console.log('error:' + err));

deliveryClient.item('warrior')
  .getPromise()
    .then(response => console.log(response))
    .catch(err => console.log('error:' + err));
```

### Creating models

Every content type needs to have a corresponding class defined in both JavaScript & TypeScript. Each model class needs to extend the `ContentItem` class and each element needs to use one of the supported fields. For example, if you define a Text element in your content type, you need to use a `TextField` in your model:

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

/**
 * Each content type needs to have model class
 */
class Movie extends KenticoCloud.ContentItem {
    constructor() {
        super();
    }
}
```

Supported fields: `TextField`, `MultipleChoiceField`, `DateTimeField`, `RichTextField`, `NumberField`, `AssetsField`, `UrlSlugField` and `TaxonomyField`

#### Don't want to waste time creating models manually? 

Try [Kentico Cloud model generator utility](https://www.npmjs.com/package/kentico-cloud-model-generator-utility) package that can generate `typescript` models out of your Kentico Cloud project automatically.

### Initializing DeliveryClient

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');
var Movie =  require('./movie'); // use your own path to movie class model

var projectId = 'projectId';

var typeResolvers = [
    new KenticoCloud.TypeResolver('movie', () => new Movie()),
];

var config = new KenticoCloud.DeliveryClientConfig(projectId, typeResolvers);

var deliveryClient = new KenticoCloud.DeliveryClient(config);
```

### Using query parameters

You can combine query parameters. For more information about parameters, see the [Kentico Cloud API reference](https://developer.kenticocloud.com/v1/reference#listing-response).

Supported query parameters: `depthParameter`, `elementsParameter`, `limitParameter`, `orderParameter`, `skipParameter` and `languageParameter`.


```javascript
deliveryClient.items()
  .type('movie')
  .limitParameter(5)
  .skipParameter(2)
  .get()
  .subscribe(response => console.log(response));
```

### Filtering

This example returns all **Movie** content items whose **title** element is equal to **Warrior**. Filters are also considered query parameters and can be combined. See [Content filtering](https://developer.kenticocloud.com/v1/reference#content-filtering) in the Kentico Cloud API reference for more general examples.

Supported filters: `type`, `types`, `allFilter`, `anyFilter`, `containsFilter`, `equalsFilter`, `greaterThanFilter`, `greaterThanOrEqualFilter`, `infilter`, `lessThanFilter`, `lessThanOrEqualFilter`, `rangeFilter`.

```javascript
deliveryClient.items()
  .type('movie')
  .equalsFilter('elements.title', 'Warrior')
  .get()
  .subscribe(response => console.log(response));
```

### Sorting

```javascript
deliveryClient.items()
  .type('movie')
  .orderParameter('elements.title', SortOrder.desc)
  .get()
  .subscribe(response => console.log(response));
```

### Getting localized items

You can specify the [language of items](https://developer.kenticocloud.com/v1/docs/localization) with `languageParameter` of a particular query. You can also specify default language that will be used if `languageParameter` is not used during the initialization of `DeliveryClientConfig`. 

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

var deliveryClient = new KenticoCloud.DeliveryClient(
  new KenticoCloud.DeliveryClientConfig('projectId', [],
  {
    defaultLanguage: 'es'
  })
)

// gets items in 'es' language because it is marked as default
deliveryClient.item('warrior')
  .get()
  .subscribe(response => console.log(response));

// gets items in 'en' language because language parameter has priority over default one
deliveryClient.item('warrior')
  .languageParameter('en')
  .get()
  .subscribe(response => console.log(response));
```

### Property binding in models

Kentico Cloud returns all element names in **lowercase**. Because Javascript properties are case sensitive, the binding will fail if your property is called, for example, *firstName*. You can either use **lowercase only properties** or use a custom resolver to bind fields to their proper names:

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

class Actor extends KenticoCloud.ContentItem {

    constructor() {
        super({
          propertyResolver: (fieldName => {
            if (fieldName === 'firstname') { // lowercase field returned by Kentico delivery API
              return 'firstName'; // name of 'Actor.firstName' property
            }
            if (fieldName === 'lastname') {
              return 'lastName';
            }
          return fieldName;
      })
    }
}
```

### Preview mode

You can enable the preview mode either globally (when initializing the DeliveryClient) or per query. For example, you might disable preview mode globally, but enable it for one particular query for testing purposes. In each case, you need to set `previewApiKey` in the DeliveryClientConfig.

#### Enabling preview mode globally

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

var previewApiKey = 'previewApiKey';
var projectId = 'projectId';

var deliveryClient = new KenticoCloud.DeliveryClient(
  new KenticoCloud.DeliveryClientConfig(projectId, [], 
        {
            enablePreviewMode: true,
            previewApiKey: previewApiKey
        })
    )
```

#### Enabling preview mode per query

<table>

```javascript
deliveryClient.items()
  .type('movie')
  .queryConfig({
    usePreviewMode: true
  })
  .get()
  .subscribe(response => console.log(response));
```

### Secured delivery API mode

**Important:** Using secured delivery API is recommend only in cases where the query is not run on a client because otherwise you will expose the API Key publicly. For example, using secured delivery API in a node.js is ok, but using it in a web application is not because anyone could see the key.

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

var securedApiKey= 'secret';
var projectId = 'projectId';

var deliveryClient = new KenticoCloud.DeliveryClient(
  new KenticoCloud.DeliveryClientConfig(projectId, [], 
        {
            enableSecuredMode: true,
            securedApiKey: securedApiKey
        }
  )
)
```

As with preview mode, you can also override global settings on query level:

```javascript
deliveryClient.items()
  .type('movie')
  .queryConfig({
    useSecuredMode: true
  })
  .get()
  .subscribe(response => console.log(response));
```

### URL Slugs (links)

#### Resolving URL slugs (links) globally

The URL slugs (links) can be resolved in the `URLSlugField` or `RichTextField` fields. The way how links are resolved depends on the `linkResolver` which can be defined either globally in model definition, or by using the `queryConfig` method of a particular API call. The query resolver has priority over the globally defined one.

To access the URL, call `getUrl` method.

Note that when resolving links in RichTextField, you resolve all of them with a single link resolver. For this reason, it is recommended that you specify the `type` of the content type you want to resolve.

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

class Actor extends KenticoCloud.ContentItem {

    constructor() {
        super({
            linkResolver: (link) => {
              return `/actors/${url_slug}`;
            }
        });
    }
}

// get url 
// Note: The 'slug' in this case references the codename of your field defined in Kentico Cloud
deliveryClient.item('tom_hardy')
  .get()
  .subscribe(response => console.log(response.item.slug.getUrl()));
```

#### Resolving URL slugs (links) per query

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

deliveryClient.item('tom_hardy')
  .queryConfig({
    linkResolver: (link) => {
        if (link.type === 'actor'){
          return `/actors/${urlSlug}`;
        }
        else if (link.type === 'movie'){
          return `/movies/${urlSlug}`;
        }
        return 'unkown-type-link';
      }
  })
  .get()
  .subscribe(response => console.log(response.item.slug.getUrl()));
```

### Resolving modular content in Rich text fields

If you have a modular content item inside a Rich text element, you need to define how each content type resolves to the HTML that will be rendered. This can be done globally for each type using the `richTextResolver` option, or per query. The following example shows how to resolve the `Actor` modular items used in all your rich text fields.

#### Globally

```javascript
var KenticoCloud = require('kentico-cloud-delivery-typescript-sdk');

class Actor extends KenticoCloud.ContentItem {
  constructor() {
    super({
        richTextResolver: (item) => {
          return `<h3>${item.name.text}</h3>`;
        }
      })
    }
}

class Movie extends KenticoCloud.ContentItem {
}

deliveryClient.item('pain_and_gain')
  .get()
  .subscribe(response => {
    console.log(response.item.plot.getHtml());
    // Example output:
    // {html from your rich text field before the modular content}
    // <h3>Dwayne Johnson</h3>
    // {html from your rich text field after the modular content}
  });

```

#### Locally per query

You can specifically define a resolver for a particular query. Resolver defined this way has priority over the globally defined one.

```javascript

deliveryClient.item('pain_and_gain')
    queryConfig({
      richTextResolver: (item) => {
        if (item.system.type == 'actor') {
          return `<h2>${actor.name.text}</h2>`;
        }
    })
  })
  .subscribe(response => {
    console.log(response.item.plot.getHtml());
    // Example output:
    // {html from your rich text field before the modular content}
    // <h3>Dwayne Johsnon</h3>
    // {html from your rich text field after the modular content}
  });
```

## Getting content types

To retrieve information about your content types, you can use the `type` and `types` methods.

```javascript
deliveryClient
  .type('movie') // codename of the type
  .get()
  .subscribe(response => console.log(response));

deliveryClient.types()
  .get()
  .subscribe(response => console.log(response));
```

## Working with taxonomies

To retrieve information about your taxonomies, you can use the `taxonomy` and `taxonomies` methods.

```javascript
deliveryClient  
  .taxonomy('taxonomyGroupName') // codename of the Taxonomy group
  .get()
  .subscribe(response => console.log(response));
  });  

deliveryClient  
  .taxonomies()
  .get()
  .subscribe(response => console.log(response));
  });
```

## Client configuration 

Following table shows a list of properties that can be configured within `DeliveryClientConfig`:

| Property        | type| description|
| ------------- |:-------------:| -----:|
| projectId      | string | ProjectId of your Kentico Cloud project|
| typeResolvers| TypeResolver[] | List of resolvers that are used to create strongly typed objects from Kentico Cloud response|
| enableAdvancedLogging| boolean | Indicates if advanced (developer's) issues are logged in console. Enable for development and disable in production.|
| previewApiKey| string| Preview API key used to get unpublished content items |
| enablePreviewMode| boolean| Indicates if preview mode is enabled globally. This can be overriden on query level|
| defaultLanguage| string| Sets default language that will be used for all queries unless overriden with query parameters|
| baseUrl| string| Can be used to configure custom base url (i.e. for testing) |
| basePreviewUrl| string| Can be used to configure custom preview url |
| securedApiKey| string| Secured API key: Use secured API only when running on Node.JS server, otherwise you can expose your key|
| enableSecuredMode| boolean| Indicates if secured mode is enabled globally. This can be overriden on query level |
| retryAttempts| number | Number of retry attempts when error occures |

## Handling errors

Errors can be handled using the `error` parameter of the `subscribe` method (see [RxJS documentation](https://xgrommx.github.io/rx-book/content/getting_started_with_rxjs/creating_and_querying_observable_sequences/error_handling.html)) or the `catch` method. If the error originates with Kentico Cloud (see [error responses](https://developer.kenticocloud.com/v1/reference#error-responses)), you will get a `CloudError` model with more specific information. Otherwise, you will get an original exception.

```javascript
var KenticoCLoud = require('kentico-cloud-delivery-typescript-sdk');

deliveryClient.item('terminator_9')
  .get()
  .subscribe(response => console.log(response), err => {
    // handle Cloud specific errors
    if (err instanceof CloudError) {
      // outputs 'The requested content item 'terminator_9' was not found.'
      console.log(err.message); 
    }
    else {
      // handle generic errors
      console.log(err);
    }
  });

deliveryClient.item('terminator_9')
  .get()
  .catch(err => {
      // handle Cloud specific errors
      if (err instanceof CloudError) {
        // outputs 'The requested content item 'terminator_9' was not found.'
        console.log(err.message);
      }
      else {
        // handle generic errors
        console.log(err);
      }
    return err;
  })
  .subscribe(response => console.log(response))
```

## Debugging

### Accessing request data

Every response from this SDK contains `debug` property which can be used to view the raw request. Depending on your environment (node.js/browser), you will get either `AjaxResponse` or `IncomingMessage` models.

```typescript
deliveryClient.items<IContentItem>()
  .get()
  .subscribe(response => {
    console.log(response.debug); // AjaxResponse or IncomingMessage
  });
```

### Getting URL of a query

In case you need to get the raw URL of a request before calling it, use the `toString()` method on the `item` query.

```javascript
var queryText = deliveryClient.items()
  .type('movie')
  .limitParameter(10)
  .orderParameter('system.codename', SortOrder.desc)
  .toString();

console.log(queryText);
// outputs:
// https://deliver.kenticocloud.com/b52fa0db-84ec-4310-8f7c-3b94ed06644d/items?limit=10&order=system.codename[desc]&system.type=movie
```

## Scripts

- Use `npm test` to run all tests.
- Use `npm run dev-test` to run developer tests created in `dev-test` folder. Use this for your testing purposes.
- Use `npm run build` to generate definitions & dist from the contents of `lib` folder.
- Use `npm run coveralls` to push coverage data directly to [https://coveralls.io](https://coveralls.io). Can be executed only after running `npm test`.

## Feedback & Contribution

Feedback & Contributions are welcomed. Feel free to take/start an issue & submit PR.

