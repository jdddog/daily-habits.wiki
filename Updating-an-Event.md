In this step you will update an event when the user checks/un-checks an event checkbox. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 5
```

#### The code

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
    <script src="bower_components/angular-local-storage/dist/angular-local-storage.js"></script>
    <script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/main-controller.js"></script>
</head>
<body ng-controller="mainCtrl">
<div>
    <md-list ng-cloak>
        <md-subheader class="md-no-sticky">My habits</md-subheader>

        <md-list-item ng-repeat="event in events">
            <md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)"></md-checkbox>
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
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule']);

dailyHabits.controller('mainCtrl', function ($scope, localStorageService) {
    $scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
    $scope.calendarId = null;
    $scope.events = [];

    $scope.initialiseCalendar = function () {
        var calendarId = localStorageService.get("calendarId");

        if (calendarId == null) {
            $scope.client.addCalendar("Daily Habits").then(function (data) {
                $scope.calendarId = data.id;

                var newEvents = [
                    {title: "Run", start: new Date()},
                    {title: "Run", start: new Date()},
                    {title: "Run", start: new Date()}];

                $scope.client.addEvents($scope.calendarId, newEvents).then(function(data) {
                    localStorageService.set("calendarId", $scope.calendarId);
                    $scope.events = data;
                    $scope.$apply();
                });

            }).catch(function (error) {
                console.log(JSON.stringify(error));
            });
        } else {
            $scope.calendarId = calendarId;
            $scope.displayEvents();
        }
    };

    $scope.displayEvents = function() {
        $scope.client.listEvents($scope.calendarId).then(function(data){
            $scope.events = data;
            $scope.$apply();
        });
    };

    $scope.onEventChanged = function (event) {
        var cleanCopy = angular.copy(event);
        $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
    };

    $scope.initialiseCalendar();
});
```

#### What is the code doing?

The code is largely the same as the previous example, except for two key places.

```html
<md-list-item ng-repeat="event in events">
    <md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)"></md-checkbox>
    <p> {{ event.title }} </p>
    <md-icon class="md-secondary" ng-click="" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
</md-list-item>
```

First, in `app/index.html` we bind each events todo field to the checkbox model. Whenever the checkbox changes value, 
event.todo changes to the value of the checkbox and vice versa. We also add an event that calls a function whenever the 
value in event.todo changes, i.e. `onEventChanged(event)`.

```js
$scope.onEventChanged = function (event) {
    var cleanCopy = angular.copy(event);
    $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
};
```

Second, the `onEventChanged(event)` function has been added to our controller. The function first creates a copy of the
event to clean out custom properties AngularJS puts on repeated objects. It then calls the `updateEvent` client method
supplying the calendar id, event id and a copy of the (changed) event.

This updates the event on the database. Now if you click the checkboxes and reload the page they will stay checked!

#### Summary
The [next step](Navigation Bar) explains how to create the per-day navigation bar which controls what days events are displayed. This is done using the `findEvents` diary-api method.