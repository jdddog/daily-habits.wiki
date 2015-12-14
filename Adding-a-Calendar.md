In this part of the tutorial you will begin learning how to use the diary-api by creating your first calendar.

Before starting, make sure you have set up your development environment and installed the required dependencies as explained in [Environment Setup](Environment Setup).

In the `daily-habits` directory, run this command:

```bash
git checkout -f 1
```

This resets your workspace to step 0 of the tutorial app. Remember you can open a terminal in [WebStorm](Environment Setup#open-and-configure-project-in-webstorm).

You must repeat this for every future step in the tutorial and change the number to the number of the step you are on. This will cause any changes you made within your working directory to be lost.

#### The code
This daily habits application is driven by two key files, the HTML file app/index.html and the JavaScript file app/js/main-controller.js, displayed below.

**`app/index.html`**
```html
<!DOCTYPE html>
<html lang="en" ng-app="dailyHabits">
<head>
    <meta charset="UTF-8">
    <title>Daily Habits</title>

    <link rel="stylesheet" href="css/app.css">
    <script src="bower_components/angular/angular.min.js"></script>
    <script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/main-controller.js"></script>

</head>
<body ng-controller="dailyHabitsCtrl">
Created calendar with id: {{calendarId}}
</body>
</html>
```

**`app/js/main-controller.js`**
```js
var dailyHabits = angular.module('dailyHabits', []);

dailyHabits.controller('mainCtrl', function ($scope) {
    $scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
    $scope.calendarId = null;

    $scope.initialiseCalendar = function () {
        $scope.client.addCalendar("Daily Habits").then(function (data) {
            $scope.calendarId = data.id;
            $scope.$apply();
        }).catch(function (error) {
            console.log(JSON.stringify(error));
        });
    };

    $scope.initialiseCalendar();
});
```

#### What is the code doing?

```html
<html lang="en" ng-app="dailyHabits">
```
The `ng-app` attribute represents an Angular directive named `ngApp` (Angular uses spinal-case for its custom attributes and `camelCase` for the corresponding directives which implement them). This directive is used to flag the html element that Angular should consider to be the root element of our application. This gives application developers the freedom to tell Angular if the entire html page or only a portion of it should be treated as the Angular application. We name our ngApp 'dailyHabits' in this example.

```html
<link rel="stylesheet" href="css/app.css">
<script src="bower_components/angular/angular.min.js"></script>
<script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
<script src="js/main-controller.js"></script>
```

We then import the dependencies: our applications css file, the AngularJS JavaScript file, the diary-api JavaScript file 
and the JavaScript controller for our application. The AngularJs script registers a callback that will be executed by 
the browser when the  HTML page is fully downloaded. When the callback is executed, Angular looks for the `ngApp` directive
 and then starts the controller specified by `ng-controller`.

```html
<body ng-controller="dailyHabitsCtrl">
```

This line specifies the controller for the Angular applications, which is defined in the file `app/js/main-controller.js`.

```html
Created calendar with id: {{calendarId}}
```
The last key line of the html file shows you how to use an Angular binding, the double curly brackets, which in this case inserts the 
variable `calendarId` into the page. The `calendarId` variable is defined in `app/js/controller.js` which is explained next.

```js
var dailyHabits = angular.module('dailyHabits', []);
```

Here we setup an angular module, which we use next to define our controller.

```js
dailyHabits.controller('mainCtrl', function ($scope) {
 ...
}
```

This defines the 'mainCtrl' controller, registering it with the AngularJS module 'dailyHabits' which is loaded when
bootstrapping the Angular application. The controller allows us to establish data-binding between the model and the view.
We connected the dots between the presentation, data, and logic components as follows:

* The ngController directive, located on the <body> tag, references the name of our controller, mainCtrl (located in the
 JavaScript file `app/js/main-controller.js`).
* Properties appended to `$scope` in the controller can be referenced within the `<body ng-controller="mainCtrl">` tag.

```
$scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
$scope.calendarId = null;
```

Next, we define a `UoACalendarClient` which contains the methods used to talk to the diary-api server, the full list of
method calls can be seen [here](). An API token is already specified for `UoACalendarClient` in this example, you can 
replace it with the token you retrieved in part 3 of the tutorial.

```js
$scope.initialiseCalendar = function () {
    $scope.client.addCalendar("Daily Habits").then(function (data) {
        $scope.calendarId = data.id;
        $scope.$apply();
    }).catch(function (error) {
        console.log(JSON.stringify(error));
    });
};
```

This snippet defines a function called `initialiseCalendar`, inside we create a new calendar by calling the `addCalendar`
function of the `UoACalendarClient`. This function returns a [Promise](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Promise), which is a convenient way to handle asynchronous 
method calls in JavaScript. A promise can be in one of three states:

* pending: waiting for results.
* resolved: the operation completed successfully.
* rejected: the operation failed.

A Promise has two key methods that you should be aware of: `then` and `catch`. Both of these methods return a Promise
and so can be chained together. 

The function passed to `then` is called when the Promise is resolved, in this example,
this is when the calendar has successfully been created. The `addCalendar` Promise resolved callback returns the new
calendars data, i.e. its name and id. We then assign the calendar id to `$scope.calendarId` and update the bindings `$scope.$apply();`
so that the new calendar id is displayed on the web page.

The function passed to `catch` is called when the Promise is rejected, in this example, this is if the calendar failed
to be added.

```js
$scope.initialiseCalendar();
```

Last, we call the initialiseCalendar function.

#### Summary
The [next step](Creating an Event) explains how to create an event with the diary-api and display it in a list with the AngularJS and Angular Material.