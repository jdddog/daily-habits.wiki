In this step you will update an event when the user checks/un-checks an event checkbox. To begin, in the `daily-habits` directory, run the command:

```bash
git checkout -f 5
```

#### Updating an event
The code is largely the same as the previous example, except for two key places.

First, in `app/index.html` we bind event.todo to the checkbox model. Whenever the checkbox changes value, event.todo changes
to the value of the checkbox and vice versa. We also add an event that calls a function whenever the value in
event.todo changes.

```html
<md-list-item ng-repeat="event in events">
    <md-checkbox ng-model="event.todo" ng-change="onEventChanged(event)"></md-checkbox>
    <p> {{ event.title }} </p>
    ...
</md-list-item>
```

The `onEventChanged(event)` function creates a copy of the event (to clean out custom properties angular puts on objects)
and then to update the event on the database, it calls the `updateEvent` method. This takes a calendar id, event id and 
a copy of the event.

```js
$scope.onEventChanged = function (event) {
    var cleanCopy = angular.copy(event);
    $scope.client.updateEvent($scope.calendarId, event.id, cleanCopy);
};
```

Now if you click the checkboxes and reload the page they will stay checked!

#### Summary
The [next step](Navigation Bar) explains how to create the per-day navigation bar which controls what days events are displayed. This is done using the `findEvents` diary-api method.