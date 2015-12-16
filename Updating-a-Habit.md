In this step we will enable users to edit an existing habit. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 8
```

#### The code

Changes to **`app/index.html`**
```html
<div class="eventList">
    <md-list ng-cloak>
        <md-subheader class="md-no-sticky">My habits</md-subheader>

        <md-list-item ng-repeat="event in events">
            <md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)" ng-disabled="!isDayEditable()"></md-checkbox>
            <p> {{ event.title }} </p>
            <md-icon class="md-secondary" ng-click="openEditHabitDialog($event, event)" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
        </md-list-item>
    </md-list>
</div>
```

Changes to **`app/js/main-controller.js`**
```
$scope.openEditHabitDialog = function (event, habit) {
    $scope.selectedHabit = localStorageService.get(habit.habitId);
    $scope.selectedHabit.endDate = new Date($scope.selectedHabit.endDate);

    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'habit.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'habitCtrl'
    });
};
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
        $scope.closeDialog();

        if (!$scope.selectedHabit.hasOwnProperty('habitId')) {
            $scope.selectedHabit.habitId = uuid.v4();
            localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit);
            $scope.createEvents($scope.selectedHabit);
        }
        else
        {
            localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit);
            $scope.deleteEvents($scope.selectedHabit);
        }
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

    $scope.deleteEvents = function (habit) {
        var currentDate = moment().startOf('day');

        $scope.client.listEvents($scope.calendarId).then(function (data) {
            var eventIds = [];
            for (var i = 0; i < data.length; i++) {
                var event = data[i];
                if (habit.habitId == event.habitId && event.start >= currentDate) {
                    eventIds.push(event.id);
                }
            }

            $scope.client.deleteEvents($scope.calendarId, eventIds).then(function (data) {
                $scope.createEvents(habit);
            }).catch(function (error) {
                console.log(JSON.stringify(error));
            });
        });
    };
});
```

#### What is the code doing?

```html
<md-icon class="md-secondary" ng-click="openEditHabitDialog($event, event)" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg"></md-icon>
```

The edit habit button associated with each event in `app/index.html` now has a function that gets called when it is clicked.
 It calls `openEditHabitDialog`, with arguments for the mouse click ($event) and the selected event.
 
```js
$scope.openEditHabitDialog = function (event, habit) {
    $scope.selectedHabit = localStorageService.get(habit.habitId);
    $scope.selectedHabit.endDate = new Date($scope.selectedHabit.endDate);

    $mdDialog.show({
        scope: $scope.$new(),
        templateUrl: 'habit.tmpl.html',
        parent: angular.element(document.body),
        targetEvent: event,
        controller: 'habitCtrl'
    });
};
```

This above snippet defines the `openEditHabitDialog` function in `app/js/main-controller`. It is the same as `openNewHabitDialog`
apart from the first two lines, where we grab the existing habit associated with our event from local storage and assign it
to `$scope.selectedHabit`. The next line parses the string endDate into a Date object.

```js
$scope.saveHabit = function () {
    $scope.closeDialog();

    if (!$scope.selectedHabit.hasOwnProperty('habitId')) {
        $scope.selectedHabit.habitId = uuid.v4();
        localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit);
        $scope.createEvents($scope.selectedHabit);
    }
    else
    {
        localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit);
        $scope.deleteEvents($scope.selectedHabit);
    }
};
```

The `saveHabit` function from the habit controller has changed. We now close the dialog first. Then, if this is the first
time saving a habit (i.e. the dialog opened from the FAB button) we create a new id as before, save the habit to local storage
and create the events.

If the habit id already exists and we are instead updating a habit, we save the habit to local storage and then call the 
`deleteEvents` function, explained next. Note, it would be cleaner to implement `createEvents` and `deleteEvents` with promises
because it makes them more reusable. Documentation for AngularJS promises is
[here](https://docs.angularjs.org/api/ng/service/$q).

```js
$scope.deleteEvents = function (habit) {
    var currentDate = moment().startOf('day');

    $scope.client.listEvents($scope.calendarId).then(function (data) {
        var eventIds = [];
        for (var i = 0; i < data.length; i++) {
            var event = data[i];
            if (habit.habitId == event.habitId && event.start >= currentDate) {
                eventIds.push(event.id);
            }
        }

        $scope.client.deleteEvents($scope.calendarId, eventIds).then(function (data) {
            $scope.createEvents(habit);
        }).catch(function (error) {
            console.log(JSON.stringify(error));
        });
    });
};
```

The `deleteEvents` function, shown above, calls the `listEvents` method of diary-api, then adds the event ids that belong
to the habit we are editing, to an array if they occur today or later. The `deleteEvents` function of diary-api is then
called to delete all of these events, we supply it with a calendar id and a list of event ids. When this is successful we
add the new events to our calendar with the `createEvents` controller function.

#### Summary
The [last step](Creating a Graph) explains how to create a graph to visualise the success rate of different habits.