# Route object

```
Route {
        name: 'news',
        locale: 'en',
        isDefaultLocale: false,
        forceLocale: false,
        pattern: '/news',
        page: '/newsList',
        keys: [],
        regex: { [RegexObject] },
        keyNames: [ 'locale' ],
        toPath: [Function],
        data: {},
        middlewares: []
      }
```

| name  | example  | note  |
| ------------ | ------------ | ------------ |
|  **`name`** | `home`  | name of the route you want to search |
|  **`locale`** | `it`  | locale of the route searched. This field is optional, if it is not used, the default language is used   |
