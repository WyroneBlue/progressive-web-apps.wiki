## User story
The user story/assignment i chose is: As an art lover, I want to be able to search and view art from the Rijksmuseum at home, so that I can still enjoy art during a lockdown Rijksmuseum.

## Techniques:
To build the application for the user story i chose i am going to use the techniques below.

### HTML and CSS
The techniques i am going to be using for the html and css portion are:
- Dialog: to show a mini window with information
- has selector: to check if certain elements are checke or not

### Javascript
- fetch: to fetch data from the Rijksdata API
- intersection observer: To lazyload the art items and add a animation to them.
- lazy loading: to load images only when they are in the viewport to get better performance.
- local storage: To save favorite art items(When there is time left)
- modules & exports/imports

## Sketches:
After choosing my [user story](#user-story) i started sketching. some inital ideas i has about the layout and the grid system to display the art items.
![Sketch 1](./images/schets-1.jpg)
![Sketch 2](./images/schets-2.jpg)


## The first steps
After choosing my [user story](#user-story) and [techniques](#techniques) i started setting up the project. I started by creating a the folder structure and the files i need for the project.

After setting up the project i started working on a rough layout of the application. I started by creating a grid system to display the art items. I used the grid system to display the art items. I made a rough layout so i could start working on the fetch javascript part of the application.

## Fetching data
To fetch data from the Rijksdata API you need to get an API key. I got an API key  by signing up and started working on the fetch part of the application.
first a simple fetch to get some data back which look like this:
```javascript

const apiKey = 'myApiKey';
const language = 'nl';
const base = `https://www.rijksmuseum.nl/api/${language}/collection`;
const baseWithKey = `${base}?key=${apiKey}`;

const itemCount = 10;

const response = await fetch(`${baseWithKey}&ps=${itemCount}`);
const items = await response.json();
console.log(items);
```

I checked the documentation of the Rijksdata API which parameters i could use. q is used to search for a specific item or items by an artis and ps is used to set the amount of items you want to get back. I started by using the ps parameter to get 10 items back. After getting the data back i started working on displaying the data on the page.

To read more details about fetching in my project you can go to [Fetching](Fetching.md)

## Displaying the data
After getting the data back i started working on displaying the data on the page in a grid system.
The css for the grid system looks like this:
```css
main > ul {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
}
```

I also adde an hover effect for the art title so this is only available when the user hovers over the art item.
```css
main > ul > li > h2 {
    opacity: 0;
    transition: opacity 0.3s ease-in-out;
}

main > ul > li > a:hover > h2 {
    opacity: 1;
}
```

Then you get someting like this:
![Iteration 1](./images/iteration-1.png)

## Iteration 1
After getting the data back and displaying it on the page i started working on the other html and techniques. For the Html i made the header heading and the grid toggle, so i could toggle between a 2 or 3 column system. I also made the footer button to open the search and filter windows. For the art isplay i created a infinite scroll function so i could scroll and get the next 10 art items.

For more details about the infinite scroll go to [Infinite Scroll](Infinite-scroll)

## Peer review
During the initial tests of my web application, I received some feedback from my fellow students.

The feedback I received from Danien:
- Add comments in the code, so I know what I was working on
- Try to avoid using pixels, instead use Ems and Rems or viewport units

The feedback I received from Laurens:
- The custom properties can be applied more consistently
- Check if I can improve the lazy loading and if it doesn't break my application.

### Reflection
This week went quite smooth for me if i am being honest. I did not have any trouble what so ever. Everything i wanted to do worked instantly, but it is only week 1 so thing could change. For now i am happy with the progress i made this week and i am looking forward to the next week.

## Week 2
To read week 2 go to [Week 2](Week-2).
