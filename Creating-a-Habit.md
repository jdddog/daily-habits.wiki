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

**Additions to `app/js/main-controller.js`**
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

**`app/js/habit-controller.js`**
```js
angular.module('dailyHabits').controller('habitCtrl', function ($scope, localStorageService) {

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
        $scope.createEvents($scope.selectedHabit);
    };

    $scope.createEvents = function (habit) {
        var currentDate = moment();
        var events = [];

        for (var d = 0; d < habit.numDays; d++) {
            events.push({
                title: habit.name,
                start: currentDate.clone().toDate(),
                end: currentDate.clone().toDate(),
                habitId: habit.habitId
            });

            currentDate.add(1, 'day');
        }

        $scope.client.addEvents($scope.calendarId, events).then(function (data) {
            $scope.today();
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
They are referenced in `app/index.html` and `app/habit.tmpl.html`. Note that a different controller, `habitCtrl` is used
 to control this dialog.
 
The habit dialog, defined in `app/habit.tmpl.html`, is explained next.

```html
<md-dialog aria-label="New habit" ng-cloak>
    <form ng-submit="saveHabit()">
```

The `ng-submit` tag in the above snippet contains a reference to the function that is called when the form is submitted.
 It is only called if all of the form fields marked as required are filled in and all fields pass formatting checks.
 An example of this is given next. 

```html
<md-input-container flex="100" class="inputContainer">
    <label>Habit Name</label>
    <input name="name" ng-model="selectedHabit.name" required>

    <div ng-messages="selectedHabit.name.$error">
        <div ng-message="required">This is required.</div>
    </div>
</md-input-container>
```

The above snippet defines a text box where the user can input the name of the new habit to define. Note that this field
has been marked as required. The text field is bound to the property `selectedHabit.name`, which is where we will access
the data when the form is submitted.

```html
<md-dialog-actions layout="row">
    <span flex></span>
    <md-button ng-click="closeDialog()">
        Cancel
    </md-button>
    <md-button type="submit" class="dialogDoneBtn">
        Done
    </md-button>
</md-dialog-actions>
```

The above snippet defines the buttons on the create habit form. The cancel button calls the `closeDialog` function and
the Done button makes the form submit, this is indicated through the `type="submit"` tag. As stated earlier, submission
causes the `saveHabit` function to be called.

```js
$scope.validateDate = function (date) {
    return date > moment();
};
```

This function is used by the date picker; it only allows dates greater than the current date to be selected.

```js
$scope.updateNumDays = function () {
    $scope.selectedHabit.numDays = Math.ceil(moment($scope.selectedHabit.endDate).diff(moment(), 'days', true));
};
```

The above function is called whenever the date picker value changes, calculating the number of days between now 
and the selected date. This value is assigned to the number of days numeric field.

```js
$scope.updateDate = function () {
    $scope.selectedHabit.endDate = moment().add($scope.selectedHabit.numDays, 'days').toDate();
};
```

This function is called whenever the value in the number of days numeric field changes, adding the number of days
to complete the habit to today's date and setting this as the date for the date picker.

```js
$scope.saveHabit = function () {
    $scope.selectedHabit.habitId = uuid.v4();
    localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit); //TODO: change to calendar api when can store custom fields in calendar
    $scope.closeDialog();
    $scope.createEvents($scope.selectedHabit);
};
```

The `saveHabit` function saves all of the events that make up a habit; one event for each day until the habit's target date.
A number of steps are involved in this. First, we need to be able to identify each event that belongs to a habit, so we
create a unique id to represent a habit and assign it to our habit (line 1). Second, we save this habit into local storage
 so we can retrieve it later (line 2). The dialog is closed (line 3). And then the `createEvents` function belonging to
 the controller is called (line 4).
 
```js
$scope.createEvents = function (habit) {
    var currentDate = moment();
    var events = [];

    for (var d = 0; d < habit.numDays; d++) {
        events.push({
            title: habit.name,
            start: currentDate.clone().toDate(),
            end: currentDate.clone().toDate(),
            habitId: habit.habitId
        });

        currentDate.add(1, 'day');
    }

    $scope.client.addEvents($scope.calendarId, events).then(function (data) {
        $scope.today();
    });
};
 ```
 
 Before submitting the events to the diary-api, we first need to create them. We start by initialising the current date 
 (line 1) and an array of events (line 2). Then, for all of the days we are working on our habit (up until `habit.numDays`)
 we push a new event object into the events array (lines 6-11). The key thing here is that we are setting the start and end
 dates to `currentDate` (which will be increased by 1 day next) and we are adding a custom field (`habitId`) to store our habit id.
  Line 13 increase the currentDate by 1 day using the moment.js library. The process repeats, until all of the events are
  in the event array.
 
 To add all of these events into a calendar, we use the `addEvents` method from diary-api. It takes a calendar id and the
 array of events we just created. When the events have been added, we refresh the list of events in the user interface
 (`$scope.today();`).

#### Summary
The [next step](Updating a Habit) explains how to update a habit, in particular, when the events that make up a habit change,
 how to delete the existing events and then create new events to represent the habit again.