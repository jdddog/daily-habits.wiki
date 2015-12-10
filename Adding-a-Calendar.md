In this part of the tutorial you will begin learning how to use the diary-api by creating your first calendar.

Before starting, make sure you have set up your development environment and installed the required dependencies as explained in [Environment Setup](Environment Setup).

In the `daily-habits` directory, run this command:

```bash
git checkout -f 1
```

This resets your workspace to step 0 of the tutorial app. Remember you can open a terminal in [WebStorm](Environment Setup#open-and-configure-project-in-webstorm).

You must repeat this for every future step in the tutorial and change the number to the number of the step you are on. This will cause any changes you made within your working directory to be lost.

#### Adding a calendar
This daily habits application is driven by two key files, the HTML file app/index.html and the JavaScript app/js/controller.js, both displayed below.

```html
<!DOCTYPE html>
<html lang="en" ng-app="dailyHabits">
<head>
    <meta charset="UTF-8">
    <title>Daily Habits</title>

    <link rel="stylesheet" href="css/app.css">
    <script src="bower_components/angular/angular.min.js"></script>
    <script src="../../uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/controllers.js"></script>

</head>
<body ng-controller="dailyHabitsCtrl">
Created calendar with id: {{calendarId}}
</body>
</html>
```

```js
var apiToken = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y"
var dailyHabits = angular.module('dailyHabits', []);

dailyHabits.controller('dailyHabitsCtrl', function ($scope) {
    $scope.client = new UoACalendarClient(apiToken);

    $scope.client.addCalendar("Daily Habits").then(function (args)
    {
        $scope.calendarId = args.data.id;
        $scope.$apply();
    }).catch(function (args){
        console.log(JSON.stringify(args.res));
        console.log(JSON.stringify(args.data));
    });
});
```

Running app/index.html should give you the following output (with a different calendar id).

#### What is the HTML code doing?
**`ng-app` directive**
```HTML
<html lang="en" ng-app="dailyHabits">
```
The `ng-app` attribute represents an Angular directive named `ngApp` (Angular uses spinal-case for its custom attributes and `camelCase` for the corresponding directives which implement them). This directive is used to flag the html element that Angular should consider to be the root element of our application. This gives application developers the freedom to tell Angular if the entire html page or only a portion of it should be treated as the Angular application. We name our ngApp dailyHabits in this example.

**ng-controller**
```HTML
<body ng-controller="dailyHabitsCtrl">
```
This line specifies the controller for the Angular applications, which is defined in the file `controller.js`.

**script tags**
```HTML
<script src="bower_components/angular/angular.min.js"></script>
<script src="../../uoacalendar-js/dist/uoacalendar.js"></script>
<script src="js/controllers.js"></script>
```
The first script imports the AngularJs library, which registers a callback that will be executed by the browser when the  HTML page is fully downloaded. When the callback is executed, Angular looks for the `ngApp` directive and then starts the controller specified by `ng-controller`.

The second script imports the diary-api JavaScript library.

The third script imports `controller.js` which contains our code for adding the calendar.

**Double-curly binding**

```HTML
Created calendar with id: {{calendarId}}
```
This line shows you how to use an Angular binding, the double curly brackets, which in this case inserts the variable `calendarId` into the page. The `calendarId` variable is defined in `controller.js` which explained next.

#### What is the JavaScript code doing?

#### Experiments

#### Summary
The [next step](Creating an Event) explains how to create an event with the diary-api and display it in a list with the AngularJS and Angular Material.