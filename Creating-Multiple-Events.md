In this step you will add multiple events to a calendar. In the `daily-habits` directory, run the command:

```bash
git checkout -f 3
```

#### Adding multiple events.
To add multiple events to a calendar, we use the `addEvents` method. The only difference with `addEvent` is that you supply it with an array of events (`events` parameter) and it returns an array of events when they have successfully been added (`data` parameter).

The code that changed in the JavaScript controller are listed below:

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