## What is infinite scroll
Infinite scroll is a design pattern that allows you to load and display content dynamically as a user scrolls down a web page. Instead of loading all the content at once, the page loads new content as the user reaches the bottom of the current content. This pattern is commonly used on social media sites, news websites, and other sites with a large amount of content.

Infinite scroll provides a more seamless and continuous user experience, as the user can continue scrolling through new content without needing to click a "Load More" button or wait for the next page to load.

## Intersection Observer
Intersection Observer is a JavaScript API that allows you to observe changes in the intersection between an element and its parent container or the viewport. This is particularly useful for implementing infinite scroll and lazy loading.

Here's an example of how to use Intersection Observer to trigger a function to fetch more items when an element is visible in the viewport:

```js
const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {

            // The element is visible in the viewport
            console.log('bottom of container reached');
            fetchMoreItems();
        }
    });
});

const target = document.querySelector('#more-results');
observer.observe(target);
```

In this example, we create a new `IntersectionObserver` object and pass in a callback function that is called each time an observed element intersects with its parent container or the viewport. The `entries` parameter contains an array of `IntersectionObserverEntry` objects, which provide information about the intersection between the element and its container.

We then select an element with the `querySelector` method and call the observe method on the `observer` object, passing in the target element as the argument. This tells the observer to start observing changes in the intersection between the element and its container.

## Lazyloading
We can now use Intersection Observer to implement lazy loading, which is a technique that allows you to load images and elements only when they are visible in the viewport. This can improve the performance of your site by reducing the number of images that are loaded at once.

Here's an example of how to use Intersection Observer to lazy load images:
```js
const items = document.querySelectorAll('li');

const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {

            entry.target.classList.add('loaded');
            const image = entry.target.querySelector('img');
            image.src = image.dataset.src;
        }
    });
});
```

In this example, we select all the list items in the document and create a new `IntersectionObserver` object. We then loop through the `entries` array and check if the element is visible in the viewport. If it is, we add the `loaded` class to the element and set the `src` attribute of the image to the value of the `data-src` attribute.

We can use the loaded class to style the element and the image with a transition effect to make the lazy loading more seamless.
