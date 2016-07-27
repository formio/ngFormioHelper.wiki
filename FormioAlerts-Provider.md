  - **FormioAlerts** - Keeps track of all alerts that are made within your application.
    You can add this to your page by adding the following...

    ```
<uib-alert ng-repeat="alert in alerts" type="{{alert.type}}" close="closeAlert($index)">{{alert.message}}</uib-alert>
    ```

    You can then add new alerts by doing the following.

    ```
FormioAlerts.addAlert({
    type: 'danger',
    message: 'Your session has expired. Please log in again.'
});
    ```

