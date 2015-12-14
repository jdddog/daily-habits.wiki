In this step you will add multiple events to a calendar. In the `daily-habits` directory, run the command:

```bash
git checkout -f 3
```

#### The code
The only file that has changed in this example is `app/js/main-controller.js`, displayed below.

**`app/js/main-controller.js`**
```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial']);

dailyHabits.controller('mainCtrl', function ($scope) {
    $scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
    $scope.calendarId = null;
    $scope.events = [];

    $scope.initialiseCalendar = function () {
        $scope.client.addCalendar("Daily Habits").then(function (data) {
            $scope.calendarId = data.id;

            var events = [
                {title: "Run", start: new Date()},
                {title: "Run", start: new Date()},
                {title: "Run", start: new Date()
            }];

            $scope.client.addEvents($scope.calendarId, events).then(function (data) {
                $scope.events = data;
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

```js
var events = [
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()
}];
```

We first create an array of JSON objects to represent our events. Each event needs a title and start date.

```js
$scope.client.addEvents($scope.calendarId, events).then(function (data) {
    $scope.events = data;
    $scope.$apply();
});
```

Then, to add these events to the calendar, we use the `addEvents` method. To use this method supply it with a calendar id 
and the array of events. When the resolved callback is called, we assign the new list of events to `$scope.events` and 
refresh the bindings.

The code that changed in the JavaScript controller is listed below:

**`app/js/main-controller.js`**
```js
var events = [
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()}
];

$scope.client.addEvents($scope.calendarId, events).then(function (data) {
    $scope.events = data;
    $scope.$apply();
});
```

#### Summary
The [next step](Listing Events) explains how to list events with the diary-api and how to use the same calendar after a page reload.