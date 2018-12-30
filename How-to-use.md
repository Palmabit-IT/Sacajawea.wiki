# How to use

## 1. Install

```bash
npm install @palmabit/sacajawea --save
```

## 2. Create `routes.js` inside your project:

```javascript
const { Routes } = require('@palmabit/sacajawea')

const routes = new Routes({
  locale: 'en',
  forceLocale: true,
  siteUrl: 'https://www.example.com'
})

routes
  .add('index', 'en', '/')
  .add('index', 'it', '/')
  .add('about', 'en', '/about')
  .add('about', 'it', '/chi-siamo')
  .add('news', 'en','/news/:slug', 'news-detail')
  .add('news', 'it','/notizia/:slug', 'news-detail')
  .add('contacts', 'en','/contacts', 'contacts-page', {email:'foo@bar.it'})
  .add('contacts', 'it','/contattaci', 'contact-page', {email:'foo@bar.it'})

  // also with object
  .add({
    name: 'pages',
    locale: 'it',
    pattern: '/(.*)/:slug',
    page: 'dynamic-page',
    data: {},
    update: true
  })

module.exports = routes;
```
## 3. Create a custom server
Follow official Next.js guide: 
https://nextjs.org/docs/#custom-server-and-routing

## 4. Set routes handler on `server.js` file

```javascript
// server.js
const next = require('next')
const routes = require('./routes')
const app = next({dev: process.env.NODE_ENV !== 'production'})
const handler = routes.getRequestHandler(app)

// With express -- RECOMMENDED
const express = require('express')
app.prepare().then(() => {
  express().use(handler).listen(3000)
})

// Without express
const {createServer} = require('http')
app.prepare().then(() => {
  createServer(handler).listen(3000)
})
```

## 5. Now create your page react component

If you route have match parameter on URL, all data is merged info `query`. Available inside `getInitialProps` function

> **RequestHandler automatically sets the local inside of req.locale**

```javascript
export default class News extends React.Component {
  static async getInitialProps ({query, req, res}) {
    // query.slug
    // req.locale
  }
  render () {
    // this.props.url.query.slug
  }
}
```
