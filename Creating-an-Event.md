In this part of the tutorial you will create an event with the diary-api and show it in a list of events. 

In the daily-habits directory, run this command:

```bash
git checkout -f step-2
```

#### The code
The code in the HTML file `app/index.html` and the JavaScript file `app/js/main-controller.js` has become more fleshed out.
We are now using the [Angular Material](https://material.angularjs.org/latest/) user interface component library to display
events in a list and using the diary-api to add an event to our calendar. These are displayed below.

**`app/index.html`**
```html
<!DOCTYPE html>
<html lang="en" ng-app="dailyHabits">
<head>
    <meta charset="UTF-8">
    <title>Daily Habits</title>

    <link rel="stylesheet" href="bower_components/angular-material/angular-material.min.css">
    <link rel="stylesheet" href="css/app.css">
    <script src="bower_components/angular/angular.min.js"></script>
    <script src="bower_components/angular-animate/angular-animate.min.js"></script>
    <script src="bower_components/angular-aria/angular-aria.min.js"></script>
    <script src="bower_components/angular-material/angular-material.min.js"></script>
    <script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/main-controller.js"></script>
</head>
<body ng-controller="mainCtrl">
    <div>
        <md-list ng-cloak>
            <md-subheader class="md-no-sticky">My habits</md-subheader>

            <md-list-item ng-repeat="event in events">
                <md-checkbox></md-checkbox>
                <p> {{ event.title }} </p>
               <md-icon class="md-secondary" ng-click="" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
            </md-list-item>
        </md-list>
    </div>
</body>
</html>
```

**`app/js/main-controller.js`**
```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial']);

dailyHabits.controller('mainCtrl', function ($scope) {
    $scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
    $scope.events = [];
    $scope.calendarId = null;

    $scope.initialiseCalendar = function () {
        $scope.client.addCalendar("Daily Habits").then(function (data) {
            $scope.calendarId = data.id;

            $scope.client.addEvent($scope.calendarId, {title:"Run", start: new Date()}).then(function(data){
                $scope.events.push(data);
                $scope.$apply();
            });

        }).catch(function (error) {
            console.log(JSON.stringify(error));
        });
    };

     $scope.initialiseCalendar();
});
```

#### What is the code doing?

```html
<link rel="stylesheet" href="bower_components/angular-material/angular-material.min.css">
<link rel="stylesheet" href="css/app.css">
<script src="bower_components/angular/angular.min.js"></script>
<script src="bower_components/angular-animate/angular-animate.min.js"></script>
<script src="bower_components/angular-aria/angular-aria.min.js"></script>
<script src="bower_components/angular-material/angular-material.min.js"></script>
<script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
<script src="js/main-controller.js"></script>
```

To enable the Angular Material user interface components we have imported the Angular Material CSS file and 
several Angular Material JavaScript files.

```html
<md-list ng-cloak>
    <md-subheader class="md-no-sticky">My habits</md-subheader>

    <md-list-item ng-repeat="event in events">
        <md-checkbox></md-checkbox>
        <p> {{ event.title }} </p>
       <md-icon class="md-secondary" ng-click="" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
    </md-list-item>
</md-list>
```

We have also added a [list](https://material.angularjs.org/latest/demo/list). Each list item contains a checkbox, 
an event title a button for editing the habit (each habit can have multiple events).

The statement `ng-repeat="event in events"` creates a new list item for each event in the events list. This is bound to
the `$scope.events` variable in the `app/js/main-controller.js`.

```js
$scope.calendarId = null;
$scope.events = [];
```

The first thing that has changed in `app\js\main-controller.js` is that we have defined an array of events (the same one
mentioned in the previous paragraph.

```js
$scope.client.addCalendar("Daily Habits").then(function (data) {
    $scope.calendarId = data.id;

    $scope.client.addEvent($scope.calendarId, {title:"Run", start: new Date()}).then(function(data){
        $scope.events.push(data);
        $scope.$apply();
    });
```

The second part of the file that has changed is inside the addCalendar resolved callback, where we now add an event to the
newly created calendar. When the event is successfully added we push the event into the events array and update the bindings
to display the event in the list of events.

#### Summary
The [next step](Creating Multiple Events) explains how to create multiple events.