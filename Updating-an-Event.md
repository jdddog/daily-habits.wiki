

```html
<md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)"></md-checkbox>
```

```js
$scope.onEventChanged = function (event) {
    var cleanCopy = angular.copy(event);
    $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
};
```