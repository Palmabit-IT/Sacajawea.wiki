# ROUTES API

## `Routes(options)`
`options` for constructor:

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes(options)

```
 name  | required  | default  | note  |
| ------------ | ------------ | ------------ | ------------ |
| **`locale`** |✔|| Default language  |
| **`forceLocale `** |✗| `false`  | Force all route to have locale on initial path  |
| **`siteUrl `**  |✗|  | URL of your site, used for canonical url |

## `routes.add`
This function add a new route

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes({
  locale: 'en',
  forceLocale: true,
  siteUrl: 'https://www.example.com'
})

// end of configuration

routes.add('index', 'en', '/')
```

| name  | required  | example  | note  |
| ------------ | ------------ | ------------ | ------------ |
|  **`name`** | ✔  | `home`  | name of the route  |
|  **`locale`** |  ✔ | `it`  | locale of the route. This field must always be added, even if the language of the route is the same as the default language  |
| **`pattern`** | ✔  | `/en/news/:slug`  | Route pattern (see [path-to-regexp](https://github.com/pillarjs/path-to-regexp)) to know the right way to build perfect route  |
| **`page`**  | ✗  | `news-list`  | Name of file in `./pages`  |
| **`data`**  | ✗  | ` { foo: 'bar' } `  | Custom data object  |
| **`update`**  | ✗  | ` true `  |  update route with the same name and locale |

## `routes.setLocale`

This function changes the default locale 

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes({
  locale: 'en',
  forceLocale: true,
  siteUrl: 'https://www.example.com'
})
// end of configuration

console.log(routes.locale) // en
routes.setLocale('fr')
console.log(routes.locale) // fr
```

## `routes.findByName`
Search route by name and locale

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes({
  locale: 'en',
  forceLocale: true,
  siteUrl: 'https://www.example.com'
})
// end of configuration

routes.findByName('home','en')
```

| name  | required  | example  | note  |
| ------------ | ------------ | ------------ | ------------ |
|  **`name`** | ✔  | `home`  | name of the route you want to search |
|  **`locale`** |  ✗ | `it`  | locale of the route searched. This field is optional, if it is not used, the default language is used   |

Return **route object** or **false** if route not exist


## `routes.findAndGetUrls`
This function works similarly to "findByName", but in addition to return, the route object also returns a second object that contains the url of the searched route. However, if this route is not found, an exception is thrown

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes({
  locale: 'en',
  forceLocale: true,
  siteUrl: 'https://www.example.com'
})
// end of configuration

routes.findAndGetUrls('home','en’,{ a: 1 })
```

| name  | required  | example  | note  |
| ------------ | ------------ | ------------ | ------------ |
|  **`name`** | ✔  | `home`  | name of the route you want to search |
|  **`locale`** |  ✗ | `it`  | locale of the route searched. This field is optional, if it is not used, the default language is used   |
|  **`params`** |  ✗ | `{}`  | Any parameters to be passed to the route   |