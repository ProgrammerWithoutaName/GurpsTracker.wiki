Hey! This page is empty. Needs more info!

Quick and dirty architecture plan thoughts:

Data: Use CQRS Pattern for saving data. On the front end, maybe we could use "Flow", or just the existing CQRS library.

Front End Framework: Leaning towards angular, but just needs to be something that holds up to use on mobile and desktop. 

Building/Packaging: 
Gulp
Webpack
NPM, or maybe JSPS?? for most frontend and build requirements. Try to avoid using other things.

Testing: Karma/Jasmine

UI: Maybe React? That could be fun if it works with Angular? unless flow is it's own version?? 

Language: Obviously Javascript for the front end, but going to go with ES6 and use babel.
Linting: ESLint

Things to consider: Maybe Web-Sockets if I want to enable chat..

