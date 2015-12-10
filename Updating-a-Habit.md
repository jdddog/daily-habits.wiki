In this step we will enable users to edit a habit after it has been created. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 8
```

#### The dialog

```html
<md-icon class="md-secondary" ng-click="openEditHabitDialog($event, event)" aria-label="Chat" md-svg-icon="img/icons/ic_edit_48px.svg" ng-disabled="!isDayEditable()"></md-icon>
```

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

```js
    $scope.saveHabit = function () {
        if ($scope.selectedHabit.hasOwnProperty('habitId')) {
            localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit);
            $scope.closeDialog();
            $scope.deleteEvents($scope.selectedHabit).then(function (data) {
                $scope.createEvents($scope.selectedHabit).then(function (data) {
                    $scope.today();
                });
            });
        }
        else {
            $scope.selectedHabit.habitId = uuid.v4();
            localStorageService.set($scope.selectedHabit.habitId, $scope.selectedHabit); //TODO: change to calendar api when can store custom fields in calendar
            $scope.closeDialog();
            $scope.createEvents($scope.selectedHabit).then(function (data) {
                $scope.today();
            });
        }
    };

```



```
    $scope.deleteEvents = function (habit) {
        return $q(function (resolve, reject) {
            var currentDate = moment().startOf('day');

            $scope.client.findEvents($scope.calendarId, currentDate.toDate(), null).then(function (data) {
                var eventIds = [];
                for (var i = 0; i < data.length; i++) {
                    var event = data[i];
                    if (habit.habitId == event.habitId && event.start >= currentDate) {
                        eventIds.push(event.id);
                    }
                }

                $scope.client.deleteEvents($scope.calendarId, eventIds).then(function (data) {
                    resolve(data);
                }).catch(function (error) {
                    resolve(error);
                });

            }).catch(function (error)
                {
                    console.log(JSON.stringify(error));
                    reject(error);
                }
            );
        });
    };
```

#### Summary
The [last step](Creating a Graph) explains how to create a graph to visualise the success rate of different habits.