## What are modules?
In JavaScript, modules and code splitting are two related concepts that help developers organize and optimize their code.

Modules allow developers to break their code into smaller, more manageable pieces. A module is a self-contained unit of code that can be imported and exported, making it easy to reuse and share code between different parts of an application. Modules help to prevent naming collisions and keep the global scope clean, making it easier to reason about the code and avoid bugs.

## My implementation
The way I implemented modules is by organizing my code into different files and folders. My page modules go into the page folders were i have:
- home.js (contains all combined logic for the home page)
- details.js (contains all combined logic for the details page)
- error.js (when the page is not found or individual item is not found)

The components go into the modules folder were i have:
- [artCard.js](Rendering#artcard-component) (More details)
- [router.js](Rendering#router) (More details)
- data.js (contains logic to fetch or search data)
- favorites.js (contains logic toggle favorites from the favorites list)
- helpers.js (helper functions like shorthands, get, and promise mapping)