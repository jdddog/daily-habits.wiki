In this step we will create the navigation bar, using the `findEvents` diary-api method and `moments` an easy to use JavaScript date library. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 6
```

#### The navigation bar
The html code for the navigation bar user interface is below, consisting of a toolbar with left/right nav buttons and a 
heading to display the date.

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

The goal of the daily habits app is to only show the events they have for a particular day and the navigation bar being
used to change what day of events is currently displayed. In `app\js\main-controller.js` we have changed the dates of the
three 'Run' events to be yesterday, today and tomorrow using the [moment.js](http://momentjs.com/) library. You can find
more details about using moments at momentjs.com, however, be sure to convert moments into native JavaScript Date objects
before passing them to diary-api. moments are also mutable, which means that operations change the state of the original
object.

```js

```

This function is called when the pencil toolbar button is clicked, changing the list of events to those to be completed
today.
```js
$scope.today = function () {
    $scope.displayedDay = moment();
    $scope.displayEvents();
};
```

These two functions are called by the navigation buttons, to change the displayed events to the previous or next day.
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

Lastly, this function is called by each user interface component to check if it can be edited. Only events from the 
current day can be edited.

$scope.isDayEditable = function () {
    var start = moment().startOf('day');
    var end = moment().endOf('day');
    return start <= $scope.displayedDay && $scope.displayedDay <= end;
};
```

#### Summary
The [next step](Creating a Habit) explains how to create the per-day navigation bar which controls what events are displayed, events for a particular day are filtered using the `findEvents` diary-api method.