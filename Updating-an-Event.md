In this step you will update an event when the user checks/un-checks an event checkbox. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 5
```

#### Updating an event

```html
<md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)"></md-checkbox>
```

```js
$scope.onEventChanged = function (event) {
    var cleanCopy = angular.copy(event);
    $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
};
```