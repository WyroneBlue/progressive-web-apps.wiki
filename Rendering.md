## Pages
My application is built from one index.html file that has a set header and footer and an empty main with only a ul tag in it.
The pages are rendered by using the router.js file. This file contains a function that renders the pages based on the hash. The hash is the part of the url after the #. The router.js file also contains a function that renders the error page when the hash is not found.

## Page transition
The [Router](#Routing) handles the page transitions, which are quite simple. The router.js file contains a function that renders the pages based on the hash. after the hash is changed the router will render the page and add a class to the main element. This class will trigger a transition.

The transitionPage function adds and removes the class after a set time. The time is set to 1000ms by default, but can be changed by passing in a time parameter.
```js
// toggle page transition
export function transitionPage (func, options = '', time = 1000) {

    main.classList.add('page-transition');
    setTimeout(() => {
        if(main.classList.contains('error')){
            main.classList.remove('error');
        };
        func(options);
        main.classList.remove('page-transition');
    }, time);
}
```

The transitionPage function is called in the router.js file when the hash is changed.
```js
window.addEventListener('hashchange', async () => {
    closeWindows();

    transitionPage(checkRoute);
})
```

## Routing
The routing has set routes in an object. The key is the hash and the value is the function that renders the page. The router.js file also contains a function that renders the error page when the hash is not found.
```js

// routes
const routes = {
    'home': loadHome,
    'details': showDetails,
    'error': showError,
}
```

On pageload ther will be a function that check which page to render. This function will check which hash is in the url and render the page based on that. If the hash is not found it will render the error page.
```js
const checkRoute = () => {
    const hash = window.location.hash.split('/')[0];
    if(!hash || hash === 'home'){
        routes['home']();
        setBodyId('home');
    } else if(Object.keys(routes).includes(stripHash(hash))){
        routes[stripHash(hash)]();
        setBodyId(stripHash(hash));
    } else {
        routes['error']();
    }
}

export default async() => {

    checkRoute();

    window.addEventListener('hashchange', async () => {
        closeWindows();

        transitionPage(checkRoute);
    })
}
```

!!! Note
    Note that the hashchange also runs a function that closes the windows. This is to make sure that the windows are closed when the user navigates to another page. Windows like the favorites window and search & filters window.
    And the transitionPage function is called to render the page and transitioning to them.



## ArtCard component
The artCard component is a component that is used on the explore page and the favorites window. This is a reusable component that can be used to show a card with an image, title and to save the art item.

### Params
The artCard component takes in a few params:
- item: the item that is being rendered
- saveButtonIcon: the icon that is used for the save button location
- resultsContainer: the container where the artCard is inserted
- observe: a boolean that is used to determine if the artCard should be observed or not

```js
export const artCard = async({ item, saveButtonIcon, resultsContainer, observe = false, }) => {
    ///
}
```

### Image Quality

The artcard will try to get the lowest image quality possible. If that fails it will use the webImage.url that is given by the API.
Sometimes the image cannot be fetched because of licensing issues. In that case the artCard will use a placeholder image.

```js
let img;
let alt;
try { // Try to get the low "z4" image quality

    const images = await fetchDetailImages(item.objectNumber);
    if(images && images.levels){
        const { tiles } = images.levels.filter(image => image.name === "z4")[0];
        const lowestImage = tiles[0].url.replace('http', 'https');
        img = lowestImage;
    } else {
        img = item.webImage.url;
    }
    alt = `Image for ${item.title}.`;

} catch (error) { // If that fails, use a placeholder image

    const imgPlaceholder = './assets/images/explore-placeholder.jpg';
    img = imgPlaceholder;
    alt = `Placeholder image for ${item.title}. This image is only available in the Rijksmuseum`;
}
```

### HTML structure
The artcArd component is a list item with an article inside of it. The article contains a link to the details page, an image, a title, a menu with two buttons and a button to show the menu.

This list item is inserted into the container/ul that is given to the function. And the last item in the container is returned to use for a click event listener.

The HTML structure of the artCard component is as follows:
```js
// create the html
let html = `
<li>
    <article>
        <a href="#details/${item.objectNumber}">
            <h3>${item.title}</h3>
            <img data-src="${img}" alt="${alt}">
        </a>
        <menu>
            <li>
                <button>${saveButtonIcon}</button>
            </li>
            <li>
                <button>ℹ️</button>
            </li>
        </menu>
        <button tabIndex="-1" class="${showOptions.class}">${showOptions.text}</button>
    </article>
</li>
`;

// insert the html to the given container
resultsContainer.insertAdjacentHTML('beforeend', html);

// get the last item in the container
const lastItem = resultsContainer.lastElementChild;

// add event listeners to the last item
const infoButton = $('menu li:last-of-type button', lastItem);
infoButton.addEventListener('click', (e) => showInfo(e, item));
```


### Mobile support
Because you dont have a native and fully functional hover on mobile devices, I added a button to show the menu. This button is always visible, but will show different text depending on if you are on mobile or not

artCard.js
```js
import { isMobile } from "./helpers.js";

// check if the device is mobile
if(isMobile){

    // get the options overlay button
    const optionsButton = $('article > button', lastItem);

    // if the overlay button is clicked toggle the options menu
    optionsButton.addEventListener('touchstart', (e) => {

        e.target.closest('li').classList.toggle('show-options');

        setTimeout(() => {
            e.target.closest('li').classList.add('continue-navigation');
        }, 500);

        setTimeout(() => {
            e.target.closest('li').classList.remove('continue-navigation');
            e.target.closest('li').classList.toggle('show-options');
        }, 5000);
    });
}
```

helpers.js
```js
export const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
```

## States

A list of states can be seen below:
| State | Image | When |
| --- | --- | --- |
| Skeleton | ![Skeleton](./images/skeleton.png)| When the artcard is being loaded |
| Loading | ![Loading part 1](./images/loading-bounce-1.png) | When you got to the detail page|
| Loading | ![Loading part 1](./images/loading-bounce-2.png) | The bar bounces left to right until the details data is fetched |
| Empty | ![Empty state Favorites](./images/empty-state-favorites.png) | When the favorites list is empty|
| Error | ![Error state Home](./images/error-state-home.png) | When something went wrong while fetching the data on the explore page |
| Error | ![Error page](./images/error-page.png) | When a hash or art id cannot be found |

