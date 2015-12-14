In this step we will make a dialog that lets the user input data to create a habit. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 7
```

#### The code
There are two extra files in this step, `app/habit.tmpl.html` which defines the content for the dialog and `app/js/habit-controller`
which contains a separate controller (habitCtrl) for managing habits.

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
    <script src="bower_components/node-uuid/uuid.js"></script>
    <script src="bower_components/angular-local-storage/dist/angular-local-storage.js"></script>
    <script src="bower_components/moment/moment.js"></script>
    <script src="bower_components/uoacalendar-js/dist/uoacalendar.js"></script>
    <script src="js/main-controller.js"></script>
    <script src="js/habit-controller.js"></script>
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
        </div>

        <div flex>
            <h2>Daily Habits</h2>
        </div>
    </md-toolbar>

    <md-button class="md-fab fabBtn" aria-label="Add habit" ng-click="openNewHabitDialog($event)">
        <md-icon md-svg-src="img/icons/ic_add_48px.svg"></md-icon>
    </md-button>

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

**`app/habit.tmpl.html`**
```html
<md-dialog aria-label="New habit" ng-cloak>
    <form ng-submit="saveHabit()">
        <md-dialog-content class="dialogContent">
            <h3 class="question">Habit details</h3>

            <div layout="column" class="dialogInput">
                <md-input-container flex="100" class="inputContainer">
                    <label>Habit Name</label>
                    <input name="name" ng-model="selectedHabit.name" required>

                    <div ng-messages="selectedHabit.name.$error">
                        <div ng-message="required">This is required.</div>
                    </div>
                </md-input-container>

                <md-input-container flex="100">
                    <label>Habit Description</label>
                    <textarea name="description" ng-model="selectedHabit.description" columns="1" md-maxlength="300"
                              rows="3"></textarea>
                </md-input-container>
            </div>

            <h3 class="question">When is your target for making this a habit?</h3>

            <div layout="row" layout-sm="column" layout-align="start center" class="dialogInput">
                <md-input-container flex>
                    <label>Number of days</label>
                    <input required type="number" step="any" min="1"
                           max="1000" ng-model="selectedHabit.numDays" ng-change="updateDate()"/>
                </md-input-container>
                <md-datepicker ng-model="selectedHabit.endDate" md-placeholder="Enter date" ng-change="updateNumDays()"
                               md-date-filter="validateDate" flex></md-datepicker>
            </div>
        </md-dialog-content>

        <md-dialog-actions layout="row">
            <span flex></span>
            <md-button ng-click="closeDialog()">
                Cancel
            </md-button>
            <md-button type="submit" class="dialogDoneBtn">
                Done
            </md-button>
        </md-dialog-actions>
    </form>
</md-dialog>
```

**Additions to `app/habit.tmpl.html`**
```js
$scope.openNewHabitDialog = function (event) {
    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'habit.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'habitCtrl'
    });
};

$scope.closeDialog = function()
{
    $mdDialog.hide('');
};
```

**`app/js/habit-controller`**
```js
angular.module('dailyHabits').controller('habitCtrl', function ($scope, localStorageService, $q) {

    $scope.validateDate = function (date) {
        return date > moment();
    };

    $scope.updateNumDays = function () {
        $scope.selectedHabit.numDays = Math.ceil(moment($scope.selectedHabit.endDate).diff(moment(), 'days', true));
    };

    $scope.updateDate = function () {
        $scope.selectedHabit.endDate = moment().add($scope.selectedHabit.numDays, 'days').toDate();
    };

    $scope.saveHabit = function () {
        $scope.selectedHabit.habitId = uuid.v4();
        localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit); //TODO: change to calendar api when can store custom fields in calendar
        $scope.closeDialog();
        $scope.createEvents($scope.selectedHabit).then(function (data) {
            $scope.today();
        });
    };

    $scope.createEvents = function (habit) {
        return $q(function (resolve, reject) {
            var currentDate = moment();
            var events = [];

            for (var d = 0; d < habit.numDays; d++) {
                var day = currentDate.day();

                events.push({
                    title: habit.name,
                    start: currentDate.clone().toDate(),
                    end: currentDate.clone().toDate(),
                    habitId: habit.habitId
                });

                currentDate.add(1, 'day');
            }

            $scope.client.addEvents($scope.calendarId, events).then(function (data) {
                resolve(data);
            }).catch(function (error) {
                reject(error);
            });
        });
    };
});
```

#### What is the code doing?

```js
<md-button class="md-fab fabBtn" aria-label="Add habit" ng-click="openNewHabitDialog($event)">
    <md-icon md-svg-src="img/icons/ic_add_48px.svg"></md-icon>
</md-button>
```

The key change in `app/index.html` is the addition of a floating action button, which when clicked opens the create
habit dialog window.

```js
$scope.openNewHabitDialog = function (event) {
    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'habit.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'habitCtrl'
    });
};

$scope.closeDialog = function()
{
    $mdDialog.hide('');
};
```

The above functions from the main controller are used to open and close the habit dialog described above. 
They are referenced in `app/index.html` and `app/habit.tmpl.html`. Note that a different controller is used to control this dialog.

```html
<md-dialog aria-label="New habit" ng-cloak>
    <form ng-submit="saveHabit()">
```

The habit dialog is explain `app/habit.tmpl.html`

The next 

The following code creates a dialog with a form containing details of a habit, including a name, description and end date
(or number of days). When the Done button is clicked, the `saveHabit` function is called. The dialog code is stored in a 
separate html file.

**`app/habit.tmpl.html`**
```html
<md-dialog aria-label="New habit" ng-cloak>
    <form ng-submit="saveHabit()">
        <md-dialog-content class="dialogContent">
            <h3 class="question">Habit details</h3>

            <div layout="column" class="dialogInput">
                <md-input-container flex="100" class="inputContainer">
                    <label>Habit Name</label>
                    <input name="name" ng-model="selectedHabit.name" required>

                    <div ng-messages="selectedHabit.name.$error">
                        <div ng-message="required">This is required.</div>
                    </div>
                </md-input-container>

                <md-input-container flex="100">
                    <label>Habit Description</label>
                    <textarea name="description" ng-model="selectedHabit.description" columns="1" md-maxlength="300"
                              rows="3"></textarea>
                </md-input-container>
            </div>

            <h3 class="question">When is your target for making this a habit?</h3>

            <div layout="row" layout-sm="column" layout-align="start center" class="dialogInput">
                <md-input-container flex>
                    <label>Number of days</label>
                    <input required type="number" step="any" min="1"
                           max="1000" ng-model="selectedHabit.numDays" ng-change="updateDate()"/>
                </md-input-container>
                <md-datepicker ng-model="selectedHabit.endDate" md-placeholder="Enter date" ng-change="updateNumDays()"
                               md-date-filter="validateDate" flex></md-datepicker>
            </div>
        </md-dialog-content>

        <md-dialog-actions layout="row">
            <span flex></span>
            <md-button ng-click="closeDialog()">
                Cancel
            </md-button>
            <md-button type="submit" class="dialogDoneBtn">
                Done
            </md-button>
        </md-dialog-actions>
    </form>
</md-dialog>
```



**`app\js\main-controller.js`**



#### Saving the habit
A habit is a collection of events, so to save the habit, we need to create an event for each day, give them a common
id so that we can associate them with a habit and save them to the database.

We use a second controller to control the saving and updating of habits: 

**`app\js\habit-controller.js`**

```js

angular.module('dailyHabits').controller('habitCtrl', function ($scope, localStorageService, $q) {

    $scope.validateDate = function (date) {
        return date > moment();
    };

    $scope.updateNumDays = function () {
        $scope.selectedHabit.numDays = Math.ceil(moment($scope.selectedHabit.endDate).diff(moment(), 'days', true));
    };

    $scope.updateDate = function () {
        $scope.selectedHabit.endDate = moment().add($scope.selectedHabit.numDays, 'days').toDate();
    };

    $scope.saveHabit = function () {
        $scope.selectedHabit.habitId = uuid.v4();
        localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit); //TODO: change to calendar api when can store custom fields in calendar
        $scope.closeDialog();
        $scope.createEvents($scope.selectedHabit).then(function (data) {
            $scope.today();
        });
    };

    $scope.createEvents = function (habit) {
        return $q(function (resolve, reject) {
            var currentDate = moment();
            var events = [];

            for (var d = 0; d < habit.numDays; d++) {
                var day = currentDate.day();

                events.push({
                    title: habit.name,
                    start: currentDate.clone().toDate(),
                    end: currentDate.clone().toDate(),
                    habitId: habit.habitId
                });

                currentDate.add(1, 'day');
            }

            $scope.client.addEvents($scope.calendarId, events).then(function (data) {
                resolve(data);
            }).catch(function (error) {
                reject(error);
            });
        });
    };
});

```

#### Summary
The [next step](Updating a Habit) explains how to update a habit, in particular, how to delete multiple events and then create multiple events again.