In this step you will list the events in a calendar and use the same calendar after a page refresh. In the `daily-habits` directory, run the command:

```bash
git checkout -f 4
```

#### The code

**`app/js/main-controller.js`**
```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule']);

dailyHabits.controller('mainCtrl', function ($scope, localStorageService) {
    $scope.client = new UoACalendarClient("eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJvcmlnX2lhdCI6MTQyMjQ5ODk0OSwiZXhwIjoxNDIyNDk5MjQ5LCJ1c2VyX2lkIjoyLCJ1c2VybmFtZSI6ImRldmVsb3BlciIsImVtYWlsIjoidGVzdEBhdWNrbGFuZC5hYy5ueiJ9.7jLkEBovT2HvT2noL4xdIhddaY8wpZpEVYEDHnnNm1Y");
    $scope.events = [];
    $scope.calendarId = null;

    $scope.initialiseCalendar = function () {
        var calendarId = localStorageService.get("calendarId");

        if (calendarId == null) {
            $scope.client.addCalendar("Daily Habits").then(function (data) {
                $scope.calendarId = data.id;

                var newEvents = [
                    {title: "Run", start: new Date()},
                    {title: "Run", start: new Date()},
                    {title: "Run", start: new Date()}];

                $scope.client.addEvents($scope.calendarId, newEvents).then(function(data) {
                    localStorageService.set("calendarId", $scope.calendarId);
                    $scope.displayEvents();
                });

            }).catch(function (error) {
                console.log(JSON.stringify(error));
            });
        } else {
            $scope.calendarId = calendarId;
            $scope.displayEvents();
        }
    };

    $scope.displayEvents = function() {
        $scope.client.listEvents($scope.calendarId).then(function(data){
            $scope.events = data;
            $scope.$apply();
        });
    };

    $scope.initialiseCalendar();
});
```

**`app/index.html`**
Similar to previous example.

#### Using the same calendar
We want to use the same calendar whenever the page is reloaded so that we don't need to keep adding events all the time.
To do this we are using the [angular-local-storage](https://github.com/grevory/angular-local-storage) library,
which uses the browsers local storage to save data across sessions.

To use the [angular-local-storage](https://github.com/grevory/angular-local-storage) library, it needs to be imported 
into `app/index.html`.

```html
<script src="bower_components/angular-local-storage/dist/angular-local-storage.js"></script>
```

And also added to the list of libraries loaded by AngularJS [angular-local-storage](https://github.com/grevory/angular-local-storage).

```js
var dailyHabits = angular.module('dailyHabits', ['ngMaterial', 'LocalStorageModule']);
```

To begin with we check if local storage has a variable called "calendarId". If it doesn't, we create our calendar,
create three running events and finish by adding the id of the calendar to local storage.

```js
    $scope.initialiseCalendar = function () {
        var calendarId = localStorageService.get("calendarId");
        
        if (calendarId == null) {
```

If the "calendarId" was in local storage, then we use the stored calendar id to list our events from. This is done in the 
`displayEvents` method, described next.

```js
        } else {
            $scope.calendarId = calendarId;
            $scope.displayEvents();
        }
    };
```

#### Listing events
To get all of the events that have been added to a calendar, we use the `listEvents` method. When the events are retrieved
we assign them to the events variable and get AngularJS to refresh the bindings.

**`app/js/main-controller.js`**
```js
$scope.displayEvents = function() {
   $scope.client.listEvents($scope.calendarId).then(function(data){
      $scope.events = data;
      $scope.$apply();
   });
};
```

#### Summary
The [next step](Updating an Event) explains how to update an event when the user changes a checkbox.