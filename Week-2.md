# Progressive Web App

This week we will be building a Progressive Web App. We will be using the same codebase as last week, but we will be adding some new features to make it a Progressive Web App.

## Manifest
One of the first things we need to do is create a manifest file. The manifest is a JSON file that tells the browser about your web application and how it should behave when installed on the user's desktop or mobile device. A typical manifest file includes the following properties:
- `name`: The name of the web application as it is usually displayed to the user (e.g., among a list of other applications, or as a label for an icon).
- `short_name`: The name of the web application as it is usually displayed to the user if there is insufficient space to display the full name of the web application.
- `icons`: An array of image objects that serve as iconic representations of the web application. For example, these may be used in a list of bookmarks or as a label for an icon.
- `start_url`: The URL that loads when a user launches the web application from a device. This URL must be within the scope of the application.
- `display`: The display mode of the web application. This can be one of `fullscreen`, `standalone`, `minimal-ui`, or `browser`.
- `background_color`: The background color for the splash screen when the application is first launched on a device.
- `theme_color`: The default theme color for the application. This may be used by the application on a task switcher or splash screen.
- `description`: A description of the application.
- `scope`: The scope of the application. This is the URL that defines the navigation scope of this web application. This URL must be within the scope of the application.

This information is used by the browser to add the app to the home screen, provide a native-like experience, and display the app in the app switcher.



!!! warning
    The manifest file must be in the root of your public folder.

## Service Worker
The second thing we can do to make our node app a PWA is to add a service worker. A Service Worker is a JavaScript file that runs in the background and intercepts network requests made by your PWA. By intercepting network requests, you can cache static assets, improve offline support, and provide push notifications.

### Setting up a Service Worker
To set up a Service Worker, you need to register it in your application. You can do this in your `index.js` file by adding the following code:
```js
if (navigator.serviceWorker) {
    window.addEventListener('load', () => {
        navigator.serviceWorker.register('/sw.js').then((event) => {
            console.log('Service worker registered.');
        });
    });
}
```

## Implementing a Service Worker
To implement a Service Worker, you need to create a JavaScript file that listens to events and performs actions accordingly. You can use the cache API to cache static assets and the fetch API to intercept network requests.

### Caching static assets
You start by adding an event listener for the `install` event. This event is fired when the service worker is installed. You can use this event to cache static assets. You can do this by adding the following code to your `sw.js` file:
```js
const CACHE_NAME = 'static-v1';
const RUNTIME_CACHE_NAME = 'runtime-v1';
const BOOKMARKS_CACHE_NAME = 'bookmarks-v1';
const OFFLINE_URL = '/offline';

const CORE_ASSETS = [
    '/',
    '/?page=1',
    '/?page=2',
    '/?page=3',
    '/?page=4',
    '/?page=5',
    '/favorites',
    '/css/app.css',
    '/images/rijksmuseum-logo.jpg',
    '/fonts/MuseoModerno-VariableFont_wght.ttf',
    '/manifest.json',
    '/icons/icon-192x192.png',
    '/icons/icon-256x256.png',
    '/icons/icon-384x384.png',
    '/icons/icon-512x512.png',
    OFFLINE_URL,
];

self.addEventListener('install', (event) => {
    console.log('Service worker installed.');
    event.waitUntil(
        caches.open(CACHE_NAME)
        .then((cache) => cache.addAll(CORE_ASSETS))
        .then(() => self.skipWaiting())
    );
});
```

### Deleting old cache
After the service worker is installed, it will be activated. You can use the `activate` event to delete old caches. You do this by filtering on the cache name.
Which looks like this:
```js
self.addEventListener('activate', (event) => {
    console.log('Service worker activated.');

    event.waitUntil(
        caches.keys()
        .then((cacheNames) => {
            return Promise.all(
                cacheNames.map((cacheName) => {
                    if (cacheName !== CACHE_NAME && cacheName !== BOOKMARKS_CACHE_NAME && cacheName !== RUNTIME_CACHE_NAME) {
                        console.log('Service worker: clearing old cache.');
                        return caches.delete(cacheName);
                    }
                })
            );
        })
    );
});
```

### Intercepting network requests
When making requests to the server, the service worker will intercept the request and check if the request is in the cache. If the request is in the cache, the service worker will return the response from the cache. If the request is not in the cache, the service worker will make a request to the server and cache the response.
Which looks like this:
```js
self.addEventListener('fetch', (event) => {
    console.log('Service worker fetching.');

    // get search params
    const requestUrl = new URL(event.request.url);
    const path = requestUrl.pathname;
    const param = requestUrl.searchParams.get('page');

    if (CORE_ASSETS.includes(path)) {

        const pathWithParam = param ? `${path}?page=${param}` : path;
        event.respondWith(
            caches.open(CACHE_NAME)
            .then(cache => cache.match(pathWithParam))
            .then(response => response || fetch(event.request))
            .catch(() => caches.match(OFFLINE_URL))
        )
    } else if (requestUrl.pathname !== '/' && !requestUrl.pathname.endsWith('.js') && !requestUrl.pathname.endsWith('.jpg') && !requestUrl.pathname.endsWith('.png') && !requestUrl.pathname.endsWith('.gif')) {
        event.respondWith(
            caches.match(event.request).then(function (response) {
                return response || fetch(event.request).then(async function (response) {
                    const cache = await caches.open(CACHE_NAME);
                    cache.put(event.request, response.clone());
                    return response;
                });
            }).catch(function () {
                return caches.match(OFFLINE_URL);
            })
        );
    }
});
```

### Offline page
The offline page is shown when the user is offline and tries to visit a page that is not cached. To make the offline page work, we need to cache the offline page in the service worker. And send the offline when a page cannot not be fetched as seen in the code snippet above.

### Accessing favorites offline
To make the favorites work offline, we need to cache the favorites in the service worker. We can do this by adding the favorites to the cache when loading the page and when the user clicks on the favorite button to update the favorites.

This is how i did it:
```js
if (navigator.serviceWorker) {
    window.addEventListener('load', () => {
        navigator.serviceWorker.register('/sw.js').then(async(event) => {
            console.log('Service worker registered.');

            const cache = await caches.open(BOOKMARKS_CACHE_NAME);
            if(cache) cache.addAll(favoritesUrlList);
        });
    });
}
```
This way, the favorites are always available offline.

## Week 3
You can read about week 2 in [Week 3](./Week-3.md).

