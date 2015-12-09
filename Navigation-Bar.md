In this step we will create the navigation bar, using the `findEvents` diary-api method and `moments` an easy to use JavaScript date library. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 6
```

#### The navigation bar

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

```js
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
```