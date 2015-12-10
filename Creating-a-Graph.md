In this step we will create a popup dialog with a graph visualising the success rate of each habit. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 9
```

#### The dialog
```html
<md-button class="md-icon-button" aria-label="Statistics" ng-click="openStatsDialog($event)">
    <md-icon md-svg-icon="img/icons/ic_insert_chart_black_48px.svg"></md-icon>
</md-button>
```

**`stats.tmpl.html`**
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