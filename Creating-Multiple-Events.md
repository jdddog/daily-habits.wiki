```js
var events = [
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()
}];

$scope.client.addEvents($scope.calendarId, events).then(function (data) {
    $scope.events = data;
    $scope.$apply();
});
```