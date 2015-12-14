In this step you will list the events in a calendar and use the same calendar after a page refresh. In the `daily-habits` directory, run the command:

```bash
git checkout -f 4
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

    $scope.initialiseCalendar();
});
```

#### What is the code doing?

We want to list events from the same calendar whenever we refresh the page. To store the calendar id of a particualr calendar,
 we are using the [angular-local-storage](https://github.com/grevory/angular-local-storage) library,
which uses the browsers local storage to save data across sessions.

```html
<script src="bower_components/angular-local-storage/dist/angular-local-storage.js"></script>
```

This line imports the [angular-local-storage](https://github.com/grevory/angular-local-storage) library.

```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule']);
```

In this line we have modified our module loader to import the [angular-local-storage](https://github.com/grevory/angular-local-storage)
module (LocalStorageModule).

```js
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
```

This section has been modified to first check if local storage contains a key-value pair with a key called "calendarId".
If the "calendarId" key is not in local storage, so we add a calendar, save its id in local storage and add three events
to the calendar. If "calendarId" is in local storage we know it already exists, so we set `$scope.calendarId` to the 
previously used calendarId and then call the function `displayEvents`.
 
```js
$scope.displayEvents = function() {
    $scope.client.listEvents($scope.calendarId).then(function(data){
        $scope.events = data;
        $scope.$apply();
    });
};
```

This function uses the `listEvents` client method to retrieve all of the events for a calendar that already exists. When the 
Promise is resolved, we assign the returned events to the events array and update the bindings to display the events on the 
web page.

#### Summary
Whilst the events and calendar are the same on every page reload now, you can't update an individual event yet. 
The [next step](Updating an Event) explains how to update an event when the user changes a checkbox.