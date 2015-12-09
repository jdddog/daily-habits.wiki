In this part of the tutorial you will create an event with the diary-api and show it in a list of events.

In the daily-habits directory, run this command:

```bash
git checkout -f step-2
```

#### List of events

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

Second, we have added code within the `initialiseCalendar` function. When we are notified that a new calendar has been created (inside the function passed to `addCalendar(...).then`), the `addEvent` function is called to add an event to this calendar. When we are notified that the event has been created (inside the function passed to `addEvent(...).then`) we push the results to `$scope.events` and call `$scope.$apply()` to update the bindings. The new event is displayed in a list on the webpage because `md-list-item` repeats over each event in the array $scope.events creating a checkbox, inserting the event name into a paragraph html element and an edit button for each event.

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