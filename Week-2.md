## Intention
The goal for this week was to iterate on out user story, add routes, states and refactor our code into modules.

Last week went pretty well and i was able to get the data from the Rijksdata API and display it on the page. This week i want to improve and add some more functionality to the application.

## Performance
The first thing i did was improving the performance of the explore page. Last week I already added lazy loading with the [intersection observer](Infinite-scroll#intersection-observer) for the images so the images only load when they are in the viewport with a scale and fade in animation.
But this was not enough because most of the images were over 2k and 4k quality. So i decided to add 2 things.

### Remove the images after scrolling
Remove the images from the DOM when they are not in the viewport after you scrolled past them.

I did this by addiing logic in the else statement of the intersection observer. When the image is not in the viewport anymore i remove the image from the DOM.
```javascript
if (entry.isIntersecting) {
    image.src = image.dataset.src;
    image.onload = () => {
        image.removeAttribute('data-src')
        image.parentElement.parentElement.parentElement.classList.add('loaded');
    }
} else {
    image.parentElement.parentElement.parentElement.classList.remove('loaded');
    image.dataset.src = img;
    image.src = '';
}
```

### Use lower quality image
After checking out the Rijksdata API i found out there is another endpoint to get all images in different sizes from the same art item. I used this endpoint to get the images from the `z4` size. these were generally between around 800 x 600 pixels. And i retrieved them with the same fetch function i used to get the data from the Rijksdata API.

You can find a detailed example in [Rendering](Rendering#image-quality)

## New functionality
For the new i added a favorites window. this window is a section that can be opened on both the explore page and the detail page. This window shows all the art items that you have added to your favorites. You can add art items to your favorites by clicking on the heart icon on [the artcard](Rendering#artcard-component). You can remove art items from your favorites by clicking on the ❌ icon in the favorites window. Or by clicking on the heart icon again on the explore page.

You can see images of the like button below:
| Title | Image |
| --- | --- |
| Art card that has to be liked | ![Art item not saved on explore page](./images/save-fave-explore.png)|
| Art card that is liked | ![Art item saved on explore page](./images/saved-fave-explore.png) |
| Art card that can be removed from favorites list|![Remove art item from favorites list](./images/remove-saved-favorites.png) |
| Warning before removing an art item from the list | ![Warning messge for removing art item](./images/favorites-warning.png) |

## Routes
This week we also need to add an extra page to our application using hash and routing by using a microlibrary or writing it yourself.

I chose to give myself a challenge and do it myself using the window: hashchange event.

Basically with the rendering of the items i create an url that contains #details and the id(objectNumber) of the art item. which would look something like this: `/#details/BK-NM-13150`.

When i click the link the `hash` in the url changes and after it changes i run a function that strips the id from the url and uses that to fetch the details for the art item.

You can find a detailed example in [Routing](Rendering#Routing)

## States
I also added different state to my application to show the user that someting is happening or loading, while they wait.

## Refactoring with modules
I also refactored my code into modules. I did this by creating a `modules` and `pages` folder aside from the `main.js` file. In the `modules` folder i put all the modules that i use in my application. And in the `pages` folder i put all the pages that i use in my application.

You can find a more detailed explanation in [Modules](./Modules)

### Activity Diagram
To show the flow of the application i made an activity diagram.
![Activity Diagram](./images/activity-diagram.jpg)

## Conclusion
This week went pretty well. I was able to improve and add a lot of new functionalities to my application. I learned a lot about the window: hashchange event and how to use it. I was able to apply the different states to my application to show the user that something is happening. I already new about code splitting and modules, but i was able to apply it to my application in a much better a more useful way than i did in the past.

## Week 3
To read week 3 go to [Week 3](Week-3).