In this part of the tutorial you will begin learning how to use the diary-api by creating your first calendar.

Before starting, make sure you have set up your development environment and installed the required dependencies as explained in [Environment Setup](Environment Setup).

In the `daily-habits` directory, run this command:

```bash
git checkout -f step-0
```

This resets your workspace to step 0 of the tutorial app. Remember you can open a terminal in [WebStorm](Environment Setup#open-and-configure-project-in-webstorm).

You must repeat this for every future step in the tutorial and change the number to the number of the step you are on. This will cause any changes you made within your working directory to be lost.

#### Adding a calendar
This daily habits application is driven by two key files, the HTML file app/index.html and the JavaScript app/js/controller.js displayed below.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title></title>
</head>
<body ng-controller="dailyHabitsCtrl">
    Created Calendar: {{calendarId}}
</body>
</html>
```

```js
var apiToken = "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y"
var dailyHabits = angular.module('dailyHabits');

dailyHabits.controller('dailyHabitsCtrl', function ($scope, $mdSidenav, $mdUtil, $mdDialog, localStorageService, $q) {
    $scope.client = new UoACalendarClient(apiToken);
    $scope.calendarId = null;

    client.addCalendar("Daily Habits").then(function (args)
    {
        $scope.calendarId = args.data.id;
    }).catch(function (args){
       console.log(JSON.stringify(args.res));
       console.log(args.data);
    });
};
```

#### Experiments

#### Summary
