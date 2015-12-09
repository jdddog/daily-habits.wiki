In this step you will add multiple events to a calendar. In the `daily-habits` directory, run the command:

```bash
git checkout -f 3
```

#### Adding multiple events.
To add multiple events to a calendar, we use the `addEvents` method. To use this method supply it with a calendar id and an array of the events (`events` parameter) to add to the calendar. The `then` method returns an array of the added events  (`data` parameter).

The code that changed in the JavaScript controller is listed below:

**`app/js/main-controller.js`**
```js
var events = [
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()},
    {title: "Run", start: new Date()}
];

$scope.client.addEvents($scope.calendarId, events).then(function (data) {
    $scope.events = data;
    $scope.$apply();
});
```

#### Summary
The [next step](Listing Events) explains how to list events with the diary-api and how to keep using the same calendar (rather than creating a new one on every page refresh).