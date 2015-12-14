In this step we will create the navigation bar, using the `findEvents` diary-api method and `moments` an easy to use JavaScript date library. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 6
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
    <script src="bower_components/moment/moment.js"></script>
    <script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/main-controller.js"></script>
</head>
<body ng-controller="mainCtrl">
    <md-toolbar class="md-tall" layout="column">
        <div flex layout="row" layout-align="center center">
            <div flex layout-align="center" class="md-toolbar-tools">
                <md-button class="md-icon-button" aria-label="Previous week" ng-click="previousDay()" >
                    <md-icon md-svg-icon="img/icons/ic_chevron_left_48px.svg"></md-icon>
                </md-button>

                <h2 class="toolbarDate">{{currentDateStr}}</h2>

                <md-button class="md-icon-button" aria-label="Next week" ng-click="nextDay()">
                    <md-icon md-svg-icon="img/icons/ic_chevron_right_48px.svg"></md-icon>
                </md-button>
            </div>
        </div>
    </md-toolbar>

    <div class="eventList">
        <md-list ng-cloak>
            <md-subheader class="md-no-sticky">My habits</md-subheader>

            <md-list-item ng-repeat="event in events">
                <md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)" ng-disabled="!isDayEditable()"></md-checkbox>
                <p> {{ event.title }} </p>
               <md-icon class="md-secondary" ng-click="" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg" ng-disabled="!isDayEditable()"></md-icon>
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
    $scope.displayedDay = moment();

    $scope.initialiseCalendar = function () {
        var calendarId = localStorageService.get("calendarId");

        if (calendarId == null) {
            $scope.client.addCalendar("Daily Habits").then(function (data) {
                $scope.calendarId = data.id;

                var today = moment();
                var ytd = today.clone().subtract(1, 'day');
                var tmr = today.clone().add(1, 'day');

                var newEvents = [
                    {title: "Run", start: today.toDate()},
                    {title: "Run", start: ytd.toDate()},
                    {title: "Run", start: tmr.toDate()}];

                $scope.client.addEvents($scope.calendarId, newEvents).then(function(data) {
                    localStorageService.set("calendarId", $scope.calendarId);
                    $scope.today();
                });

            }).catch(function (error) {
                console.log(JSON.stringify(error));
            });
        } else {
            $scope.calendarId = calendarId;
            $scope.today();
        }
    };

    $scope.displayEvents = function() {
        $scope.currentDateStr = $scope.displayedDay.format('ddd Do MMM YYYY');
        var begin = $scope.displayedDay.clone().startOf('day');
        var end = $scope.displayedDay.clone().endOf('day');

        $scope.client.findEvents($scope.calendarId, begin.toDate(), end.toDate()).then(
            function (data) {
                $scope.events = data;
                $scope.$apply();
            }
        );
    };

    $scope.onEventChanged = function (event) {
        var cleanCopy = angular.copy(event);
        $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
    };

    /*
     * Date navigation bar functions
     */

    $scope.today = function () {
        $scope.displayedDay = moment();
        $scope.displayEvents();
    };

    $scope.previousDay = function () {
        $scope.displayedDay.subtract(1, 'day');
        $scope.displayEvents();
    };

    $scope.nextDay = function () {
        $scope.displayedDay.add(1, 'day');
        $scope.displayEvents();
    };

    $scope.isDayEditable = function () {
        var start = moment().startOf('day');
        var end = moment().endOf('day');
        return start <= $scope.displayedDay && $scope.displayedDay <= end;
    };

    $scope.initialiseCalendar();
});
```

#### What is the code doing?

```html
<script src="bower_components/moment/moment.js"></script>
```

In this step of the tutorial we have imported an extra JavaScript library, called [moment.js](http://momentjs.com/). 
This is used in the controller to manipulate dates.

```html
<md-toolbar class="md-tall" layout="column">
    <div flex layout="row" layout-align="center center">
        <div flex layout-align="center" class="md-toolbar-tools">
            <md-button class="md-icon-button" aria-label="Previous week" ng-click="previousDay()" >
                <md-icon md-svg-icon="img/icons/ic_chevron_left_48px.svg"></md-icon>
            </md-button>

            <h2 class="toolbarDate">{{currentDateStr}}</h2>

            <md-button class="md-icon-button" aria-label="Next week" ng-click="nextDay()">
                <md-icon md-svg-icon="img/icons/ic_chevron_right_48px.svg"></md-icon>
            </md-button>
        </div>
    </div>
</md-toolbar>
```

This snippet of the html code defines the navigation bar user interface. It consists of a toolbar with a button to
show the previous days events, a heading to display the current day and a button to navigate to the next days events.

```html
<md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)" ng-disabled="!isDayEditable()"></md-checkbox>
```

The checkbox has been changed, now it has a statement specified for `ng-disabled`, which, if it evaluates to True, the
checkbox is disabled, else it is enabled. This is used to stop people editing events in the future and past.

```js
$scope.displayEvents = function() {
    $scope.currentDateStr = $scope.displayedDay.format('ddd Do MMM YYYY');
    var begin = $scope.displayedDay.clone().startOf('day');
    var end = $scope.displayedDay.clone().endOf('day');

    $scope.client.findEvents($scope.calendarId, begin.toDate(), end.toDate()).then(
        function (data) {
            $scope.events = data;
            $scope.$apply();
        }
    );
};
```

The `displayEvents` function has been modified. It now uses the `findEvents` method instead of `listEvents` to return events that
are scheduled for the current day. [moment.js](http://momentjs.com/) is used to format the date for the heading ($scope.currentDateStr)
and to get the beginning and end dates / times for the day. You should note that moments need to be passed into native 
JavaScript Date objects before passing them to diary-api using the toDate method. moments are also mutable, which means 
that operations change the state of the original object (hence why they are cloned).

```js
$scope.today = function () {
    $scope.displayedDay = moment();
    $scope.displayEvents();
};
```

This function is called when the page loads to set the events to the current day.

```js
$scope.previousDay = function () {
    $scope.displayedDay.subtract(1, 'day');
    $scope.displayEvents();
};

$scope.nextDay = function () {
    $scope.displayedDay.add(1, 'day');
    $scope.displayEvents();
};
```

These two functions are called by the navigation buttons, to change the displayed events to the previous or next day.
They use moment.js to add and subtract days from the `$scope.displayedDay` variable which is used in `$scope.displayEvents`.

```js
$scope.isDayEditable = function () {
    var start = moment().startOf('day');
    var end = moment().endOf('day');
    return start <= $scope.displayedDay && $scope.displayedDay <= end;
};
```

Last, this function is called by user interface components to check if it can be edited. We only want events from the 
current day to be editable.

#### Summary
The [next step](Creating a Habit) explains how to create the per-day navigation bar which controls what events are displayed, events for a particular day are filtered using the `findEvents` diary-api method.