# Week 1

The PWA Course is a continuation of the WAFS Course. In this course we will be making a Progressive Web App. The app will be a gallery app that will show you the art of the Rijksmuseum.

This time the App will be made using:
- NodeJS: For the server side functionalities
- Handlebars: For the templating
- SASS: For the styling


## Node Refactor
The focus of the first week is to refactor the WAFS App to a NodeJS App. This means that we will be using NodeJS to make a server that will be used to fetch data from the Rijksmuseum API. The server will also be used to render the pages.

### NodeJS
With NodeJS we can make a server that can be used to fetch data from the Rijksmuseum API. The server will also be used to render the pages.
This can be done by using ExpressJS. ExpressJS is a framework for NodeJS that makes it easy to make a server. It also has a lot of useful modules that can be used to make a server.

#### Installing NodeJS
To make a server with ExpressJS you need to install ExpressJS. This can be done by using the following command:
```
npm install express
```

#### Making an ExpressJS server
After installing ExpressJS you can make a server. This can be done by creating a file called server.js. In this file you can import ExpressJS and make a server. This can be done by using the following code:
```js

// Express Setup
import express from 'express';
const app = express();
const PORT = process.env.PORT || 3000;

app.listen(PORT, () => {
    console.log(`Example app listening on port ${PORT}`);
});
```


And if you want to add a route to your server you can do this by using the following code:
```js
app.get('/', (req, res) => {
    res.send('Hello World!');
});
```
Now when you visit the root of your server you will see the text "Hello World!".

But this way the server file can get very big. To make it easier to manage the server file you can move all your routes to a separate file. This can be done by creating a routes folder and create a index.js. In this file you can import ExpressJS and make a server. This can be done by using the following code:
```js
import express from 'express';
const router = express.Router();

router.get('/', (req, res) => {
    res.send('Hello World!');
});

export default router;
```

And then you can import this file in your server file. This can be done by using the following code:
```js
import express from 'express';
import router from './routes/index.js';

const app = express();
const PORT = process.env.PORT || 3000;

app.use('/', router);

app.listen(PORT, () => {
    console.log(`Example app listening on port ${PORT}`);
});
```

And to make it even more manageable you can move all your collective routes to a separate files. This can be done by creating a files for your home, detail and favorites pages. In these file you can import ExpressJS and make a server. This can be done by using the following code:
```js
// Details page
import express from 'express';
const router = express.Router();

router.get('/', (req, res) => {
    res.send('Hello World!');
});

export default router;
```

And then you can import these files in your routes/index.js file. This can be done by using the following code:
```js
import { Router } from 'express';
const router = Router();

import home from './home.js';
import details from './details.js';
import favorites from './favorites.js';
import api from './api.js';
import error from './error.js';

router.use('/api', api);
router.use('/art-piece', details);
router.use('/favorites', favorites);
router.use('/', home);
router.use('*', error);

export default router;
```

And then you can import this file in your server file. This can be done by using the following code:
```js
import express from 'express';
import router from './routes/index.js';

const app = express();
const PORT = process.env.PORT || 3000;

app.use('/', router);

app.listen(PORT, () => {
    console.log(`Example app listening on port ${PORT}`);
});
```

### Controllers
To keep your routes file clean you can move all the logic to a controller. This can be done by creating a controller file for each routing. In this file you can make a function that will be called when the route is visited. This can be done by using the following code:
```js
export const index = async (req, res) => {

    const page = {
        title: "Favorites",
        description: "This is the favorites page"
    };

    res.status(200).render('details', {
        page
    });
};
```
!!! Note that this code is using Handlebars. More about this later in [Using Handlebars](#using-handlebars).

And then you can import this file in your routes file. This can be done by using the following code:
```js
import { Router } from 'express';
const router = Router();

import { index } from '../controllers/details.js';

router.get('/', index);

export default router;
```


### Fetching data
To fetch data from the Rijksmuseum API you can use 'node-fetch' on the server. This can be done by using the following code:
```js

// Fetching data from the Rijksmuseum API
import fetch from 'node-fetch';

const apiKey = process.env.RIJKSMUSEUM_API_KEY
const language = 'nl';
const base = `https://www.rijksmuseum.nl/api/${language}/collection`;
const baseWithKey = `${base}?key=${apiKey}`;

const itemCount = 24;
const searchItemCount = 48;

export const getArt = async (req, res) => {

    const { page, raw } = req.query;

    const url = `${baseWithKey}&ps=${itemCount}&p=${page}`;

    if (!raw) {
        const response = await get(url);
        return response;
    } else {

        const response = await fetch(url);
        const { artObjects: items } = await response.json();

        res.send(items);
    }
}
```

I can access this function for my client side or server side code. For clientside i just setup a route to this function. For serverside i just call this function in my controller.
like this:
```js
// server side

// Fetching data from the Rijksmuseum API
import { getArt } from './data.js';

// Inside my controller function
const { artObject: art } = await getArt(req, res);
```

```js
// client side

// Fetching data function
export const get = async (url) => {
    try {

        const response = await fetch(url);
        if(!response.ok && response.status === 403) {
            throw new Error('This art piece is not available');
        }

        return await response.json();
    } catch (error) {
        console.error(error);
        return error;
    }
}

// Fetching data from the Rijksmuseum API
const fetchItems = async (page) => await get(`/api/art?page=${page}&raw=false`);
```

### Using Handlebars
To make it easier to render the pages you can use Handlebars. Handlebars is a templating engine that makes it easy to render pages. To use Handlebars you need to install it. This can be done by using the following command:
```
npm install express-handlebars
```

#### Folder structure
To use Handlebars in you project you first need a folder for your views. My folder structure looks like this:

- views
  - layouts:
    - [layout].hbs
  - partials
    - [partial].hbs
  - [page].hbs
  - [page].hbs

#### Layouts
The layouts folder contains the layout of your pages. These layouts contain the basic structure of your pages. These layouts can be used by all your pages. This can be done by using the following code:
```hbs
<!DOCTYPE html>
<html lang="en">
{{> head }}
<body>
    <header>
        {{> title }}
        {{> nav headline='Explore' }}
    </header>
    <main id="home" class="no-js">
        {{{body}}}
    </main>
    {{> favorites}}
    {{> filters}}
    {{> footer }}
    {{> modal }}
    {{> scripts }}
    <script src="/js/pages/home.js" type="module"></script>
</body>
</html>
```

!!! warning Body
    When rendering a page like in snippet in [Controllers](#controllers) you need to use `{{{body}}}` in your template. This will be used to render the page.

#### Partials
In the snippet above you can see that the layout uses partials like `{{> head }}` and `{{> title }}`. These are partials that you can easly reuse in your pages. These partials can be used by all your pages and layouts.
```hbs
<!-- head.hbs -->
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>{{title}}</title>
    <meta name="description" content="{{description}}">
    <link rel="stylesheet" href="/css/style.css">
</head>
```

!!! note Data
    When passing data to your page like in the snippet in [Controllers](#controllers) you can use `{{title}}` and `{{description}}` to use the data in your page or partial.

#### Setup
When you have your views structure you can setup Handlebars in your server file. This can be done by using the following code:
```js
// other imports

// HBS Setup
import path from 'path';
import { fileURLToPath } from 'url';
const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);
import { engine } from 'express-handlebars';

app.engine('hbs', engine({
    extname: 'hbs',
    defaultLayout: 'main',
    layoutsDir: __dirname + '/views/layouts/',
    partialsDir: __dirname + '/views/partials/',
}));

app.set('view engine', 'hbs');
app.set("views", path.join(__dirname, "views"));
app.use(express.static(path.join(__dirname, 'public')));

// use routes and listen to port
```

!!! warning Public
    When you want to use a public folder you need to use `app.use(express.static(path.join(__dirname, 'public')));` to make the public folder available.


### Using SASS

To use SASS in your project you need to install it. This can be done by using the following command:
```
npm install sass node-sass
```

#### Folder structure
To keep the sass files organizedI used the following folder structure:

- sass
  -components
    - [component].scss
  - pages
    - [page].scss
  - partials
    - [partial].scss
  - app.scss

All the files have to be imported in the app.scss file. Which would look like this:
```scss
// Variables
@import 'variables';

// Global styles
@import './global';

// Partials
@import './partials/header';
@import './partials/footer';
@import './partials/aside';

// Components
@import './components/spinner';
@import './components/dialog';
@import './components/card';

// Pages
@import './pages/home';
@import './pages/details';
@import './pages/offline';
```

!!! warning Stylesheet
    The browser can only read css files. So when you want to use sass you need to compile it to css. This can be done by using the following command:
    ```
    node-sass --watch resources/sass/app.scss -o public/css --output-style compressed
    ```
    So when you change something in your sass files it will be compiled to css.


## Week 2
You can read about week 2 in [Week 2](./Week-2.md).














