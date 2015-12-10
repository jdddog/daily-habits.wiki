In this part of the tutorial you will create an event with the diary-api and show it in a list of events.

In the daily-habits directory, run this command:

```bash
git checkout -f step-2
```

#### User interface

The daily habits app is built using the [Angular Material](https://material.angularjs.org/latest/) user interface component library. For this step of the tutorial we have added a [list](https://material.angularjs.org/latest/demo/list) which is populated with the events created by the diary-api in `app/main-controller.js`. Each list item (`md-list-item`) contains a checkbox (`<md-checkbox></md-checkbox>`), event title (`<p> {{ event.title }} </p>`) and a button which will be used to edit a habit later on (`<md-icon ...></md-icon>`). The items in the list are populated with the `ng-repeat="event in events"` tag, which creates an `md-list-item` for every event in the `$scope.events` array from the `app/main-controller.js` controller.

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

#### Add an event
The code has changed in two places. First, because we are using the Angular Material library, we have added it to the list of dependencies in the first line.

Second, we have added code within the `initialiseCalendar` function. When we are notified that a new calendar has been created (inside the function passed to `addCalendar(...).then`), the `addEvent` function is called to add an event to this calendar. When we are notified that the event has been created (inside the function passed to `addEvent(...).then`) we push the results to `$scope.events` and call `$scope.$apply()` to update the bindings, which results in the list of events being refreshed on the page.

**`js\main-controller.js`**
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
                $scope.displayEvents([data]);
            });

        }).catch(function (error) {
            console.log(JSON.stringify(error));
        });
    };
    
    $scope.displayEvents = function(events) {
        $scope.client.listEvents($scope.calendarId).then(function(data){
            $scope.events = data;
            $scope.$apply();
        });
    };

    $scope.initialiseCalendar();
});
```

#### Summary
The [next step](Creating Multiple Events) explains how to create multiple events.