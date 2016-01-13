In this step we will create a popup dialog with a graph visualising the success rate of habits. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 9
```

#### The code

Changes to **`app/index.html`**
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
    <script src="bower_components/node-uuid/uuid.js"></script>
    <script src="bower_components/angular-local-storage/dist/angular-local-storage.js"></script>
    <script src="bower_components/moment/moment.js"></script>
    <script src="bower_components/diary-api/dist/diary-api.js"></script>
    <script src="bower_components/d3/d3.js"></script>
    <script src="bower_components/nvd3/build/nv.d3.js"></script>
    <script src="bower_components/angular-nvd3/dist/angular-nvd3.js"></script>
    <script src="js/main-controller.js"></script>
    <script src="js/habit-controller.js"></script>
    <script src="js/stats-controller.js"></script>
</head>
<body ng-controller="mainCtrl">
    <md-toolbar class="md-tall" layout="column">

    <div flex layout="row" layout-align="center center">
        <md-button class="md-icon-button">
            <md-icon md-svg-icon="img/icons/ic_menu_48px.svg"></md-icon>
        </md-button>
    
        <div flex layout-align="center" class="md-toolbar-tools">
            <md-button class="md-icon-button" aria-label="Previous week" ng-click="previousDay()" >
                <md-icon md-svg-icon="img/icons/ic_chevron_left_48px.svg"></md-icon>
            </md-button>
    
            <h2 class="toolbarDate">{{currentDateStr}}</h2>
    
            <md-button class="md-icon-button" aria-label="Next week" ng-click="nextDay()">
                <md-icon md-svg-icon="img/icons/ic_chevron_right_48px.svg"></md-icon>
            </md-button>
        </div>
    
        <md-button class="md-icon-button" aria-label="Goto today" ng-click="today()" ng-disabled="isDayEditable()">
            <md-icon md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
        </md-button>
    
        <md-button class="md-icon-button" aria-label="Statistics" ng-click="openStatsDialog($event)">
            <md-icon md-svg-icon="img/icons/ic_insert_chart_black_48px.svg"></md-icon>
        </md-button>
    </div>
```

Changes to **`app/js/main-controller.js`**
```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule', 'nvd3']);
```

```js
$scope.openStatsDialog = function (event) {
    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'stats.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'statsCtrl'
    });
};
```

**`app/stats.tmpl.html`**
```js
<md-dialog aria-label="Statistics" ng-cloak class="dialog">
    <md-dialog-content class="dialogContent">
        <div layout="row" layout-align="start center">
            <md-input-container flex="20">
                <label>Habit</label>
                <md-select ng-model="stats.habitId" ng-change="updateGraph()">
                    <md-option ng-repeat="habit in habits" value="{{habit.habitId}}">
                        {{habit.name}}
                    </md-option>
                </md-select>
            </md-input-container>
            <md-radio-group flex="30" ng-model="stats.period" layout="row" ng-change="updateGraph()">
                <md-radio-button value=0 class="md-primary">Week</md-radio-button>
                <md-radio-button value=1>Month</md-radio-button>
                <md-radio-button value=2>Year</md-radio-button>
            </md-radio-group>
        </div>

        <nvd3 options="graphOptions" data="graphData"><svg></svg></nvd3>
    </md-dialog-content>

    <md-dialog-actions layout="row">
        <span flex></span>
        <md-button ng-click="closeDialog()" class="dialogDoneBtn">
            Done
        </md-button>
    </md-dialog-actions>
</md-dialog>
```

**`app/js/stats-controller.js`**
```js
angular.module('dailyHabits').controller('statsCtrl', function ($scope, localStorageService) {
    $scope.stats = {period: 0};
    $scope.habits = [];
    $scope.graphData = [];
    $scope.graphOptions = {
        chart: {
            type: 'pieChart',
            width: 500,
            height: 500,
            x: function (d) {
                return d.key;
            },
            y: function (d) {
                return d.y;
            },
            showLabels: true,
            duration: 100,
            labelThreshold: 0.01,
            deepWatchData: true,
            deepWatchDataDepth: 0,
            tooltip: true,            
            labelSunbeamLayout: true,
            legend: {
                margin: {
                    top: 5,
                    right: 35,
                    bottom: 5,
                    left: 0
                }
            }
        }
    };

    $scope.updateGraph = function () {
        var start = null;
        var end = null;

        if ($scope.stats.period == 0) {
            start = moment().subtract(7, 'days');
            end = moment();
        }
        else if ($scope.stats.period == 1) {
            start = moment().subtract(1, 'month');
            end = moment();
        }
        else if ($scope.stats.period == 2) {
            start = moment().subtract(1, 'year');
            end = moment();
        }

        $scope.client.findEvents($scope.calendarId, start.toDate(), end.toDate()).then(function (data) {
            var yes = 0;
            var no = 0;

            for (var i = 0; i < data.length; i++) {
                var event = data[i];

                if (event.habitId == $scope.stats.habitId) {
                    if (event.todo == true) {
                        yes++;
                    }
                    else {
                        no++;
                    }
                }
            }

            $scope.graphData.length = 0;
            $scope.graphData.push({key: "Yes (" + yes + ")", y: yes});
            $scope.graphData.push({key: "No (" + no + ")", y: no});
        });
    };

    $scope.updateHabitDropdownData = function () {
        var keys = localStorageService.keys();
        $scope.habits.length = 0;

        for (var i = 0; i < keys.length; i++) {
            var item = localStorageService.get(keys[i]);
            if (item.hasOwnProperty('habitId')) {
                $scope.habits.push(item);
            }
        }

        if ($scope.habits.length > 0) {
            $scope.stats.habitId = $scope.habits[0].habitId;
        }
    };

    $scope.updateHabitDropdownData();
    $scope.updateGraph();
});
```

#### What is the code doing?

```html
<script src="bower_components/d3/d3.js"></script>
<script src="bower_components/nvd3/build/nv.d3.js"></script>
<script src="bower_components/angular-nvd3/dist/angular-nvd3.js"></script>
```

We have imported [Angular-nvD3](http://krispo.github.io/angular-nvd3/#/), a graph library we will be using to create our graphs.

```html
<md-button class="md-icon-button" aria-label="Statistics" ng-click="openStatsDialog($event)">
    <md-icon md-svg-icon="img/icons/ic_insert_chart_black_48px.svg"></md-icon>
</md-button>
```

In the toolbar in `app/index.html` we have added a button to open the new statistics dialog. When the button is clicked,
it calls `openStatsDialog` in the main controller (below).

```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule', 'nvd3']);
```

In the above line, from `app/js/main-controller.js` we have imported the nvd3 library into angular to enable us to display graphs.

```js
$scope.openStatsDialog = function (event) {
    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'stats.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'statsCtrl'
    });
};
```

The above snippet opens the statistics dialog, handing over control to statsCtrl, defined in `app/js/stats-controller.js`.

The statistics dialog is explained next.

```html
<md-input-container flex="20">
    <label>Habit</label>
    <md-select ng-model="stats.habitId" ng-change="updateGraph()">
        <md-option ng-repeat="habit in habits" value="{{habit.habitId}}">
            {{habit.name}}
        </md-option>
    </md-select>
</md-input-container>
```

It has a drop down menu to choose which habit we are graphing. When the selection changes, `updateGraph` is called.

```html
<md-radio-group flex="30" ng-model="stats.period" layout="row" ng-change="updateGraph()">
    <md-radio-button value=0 class="md-primary">Week</md-radio-button>
    <md-radio-button value=1>Month</md-radio-button>
    <md-radio-button value=2>Year</md-radio-button>
</md-radio-group>
```

We also have three radio buttons which are used to change the date range we are graphing. When they change, `updateGraph`
 is called as well.
 
 ```html
 <nvd3 options="graphOptions" data="graphData"><svg></svg></nvd3>
 ```
 
This html element is where the graph will be inserted. Take note of the values in the options and data tags.

```js
angular.module('dailyHabits').controller('statsCtrl', function ($scope, localStorageService) {
    $scope.stats = {period: 0};
    $scope.habits = [];
    $scope.graphData = [];
    $scope.graphOptions = {
        chart: {
            type: 'pieChart',
            width: 500,
            height: 500,
            x: function (d) {
                return d.key;
            },
            y: function (d) {
                return d.y;
            },
            showLabels: true,
            duration: 100,
            labelThreshold: 0.01,
            deepWatchData: true,
            deepWatchDataDepth: 0,
            tooltip: true,
            labelSunbeamLayout: true,
            legend: {
                margin: {
                    top: 5,
                    right: 35,
                    bottom: 5,
                    left: 0
                }
            }
        }
    };
```

In `app/js/stats-controller.js`, we define a new controller, `statsCtrl` and define several variables. `$scope.stats` holds
information from the drop down and radio buttons. `$scope.graphData = [];` is read by the graph defined in `app/index.html`.
`$scope.graphOptions` sets the options for a pie chart, see the [Angular-nvD3](http://krispo.github.io/angular-nvd3/#/)
documentation for more details.

Make sure that `deepWatchData` is set to true, which ensures that the graph is updated when `graphData` changes.

```js
$scope.updateGraph = function () {
    var start = null;
    var end = moment();

    if ($scope.stats.period == 0) {
        start = moment().subtract(7, 'days');
    }
    else if ($scope.stats.period == 1) {
        start = moment().subtract(1, 'month');
    }
    else if ($scope.stats.period == 2) {
        start = moment().subtract(1, 'year');
    }
```

The first part of `updateGraph` chooses the start and end date for searching for events. The end date is today's date. 
Based on the radio buttons in the dialog, the start date is either 1 week before today, 1 month before today, or 1 year 
before today.

```js
$scope.client.findEvents($scope.calendarId, start.toDate(), end.toDate()).then(function (data) {
    var yes = 0;
    var no = 0;

    for (var i = 0; i < data.length; i++) {
        var event = data[i];

        if (event.habitId == $scope.stats.habitId) {
            if (event.todo == true) {
                yes++;
            }
            else {
                no++;
            }
        }
    }

    $scope.graphData.length = 0;
    $scope.graphData.push({key: "Yes (" + yes + ")", y: yes});
    $scope.graphData.push({key: "No (" + no + ")", y: no});
});
```

This snippet calculates the statistics for the graph, the number of events that were successfully completed, and the number
that were not successful.

To calculate this, we loop over all of the returned events and only calculate statistics for the events associated with the
habit selected in the drop down box.

Last, we push the tallied up data into the `graphData` array, which is bound to the Angular-nvD3 graph. It will update automatically
when new data is pushed into it.

```js
$scope.updateHabitDropdownData = function () {
    var keys = localStorageService.keys();
    $scope.habits.length = 0;

    for (var i = 0; i < keys.length; i++) {
        var item = localStorageService.get(keys[i]);
        if (item.hasOwnProperty('habitId')) {
            $scope.habits.push(item);
        }
    }

    if ($scope.habits.length > 0) {
        $scope.stats.habitId = $scope.habits[0].habitId;
    }
};
```

This function fills in the habit drop down box based on data from local storage.

```js
$scope.updateHabitDropdownData();
$scope.updateGraph();
```

This snippet comes at the end of the controller, updating the habit drop down box and the graph when the dialog first
loads.

Now, when you change the habit in the habit drop down the graph should now change!

#### Summary
That's it!