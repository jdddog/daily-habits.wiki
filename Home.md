A great way to get started with the uoa-diary-api is to complete this tutorial, which walks you through creating an example 
application. The application you will build allows a person to define and keep track of activities that they want to become 
habits. The habits for the current day can be checked off when they are done, graphs can also be visualized summarizing 
your progress on making an activity a habit.

![Daily habits app](https://raw.githubusercontent.com/jdddog/daily-habits/tutorial/tutorial/daily-habits.png)

TODO: describe the app in more detail

The goal of the daily habits app is to only show the events they have for a particular day and the navigation bar being
used to change what day of events is currently displayed. In `app\js\main-controller.js` we have changed the dates of the
three 'Run' events to be yesterday, today and tomorrow using the [moment.js](http://momentjs.com/) library. You can find
more details about using moments at momentjs.com, however, 

When you have finished the tutorial you will be able to:

* Setup your web development environment.
* Use WebStorm to run and debug web applications.
* Use basic git commands.
* Use npm and bower to download JavaScript dependencies.
* Get your dairy-api token.
* Create calendars with the uoa-diary-api.
* Create events in a calendar.
* Create custom fields for calendars and events.
* Find events.
* Update events.
* Delete events.

The daily habits application is written with the [AngularJS](https://angularjs.org/) JavaScript framework and [Angular Material](https://material.angularjs.org/latest/) user interface components. Some details about these frameworks will be provided in the tutorial, however more details can be found on their respective home pages.

To begin the tutorial start with setting up your [web development environment](Environment-Setup).