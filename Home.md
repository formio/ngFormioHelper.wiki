# ngFormioHelper Docs

#### Note: Relative to your index.html, there must be a views/user/auth.html

Required files (relative to index.html):
- views/user/auth.html
- views/user/(any "name" instances of the .register method).html

## FormioProvider

__.setBaseUrl(url);__


<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>url</td>
        <td>String</td>
        <td>The base url to your Form.io account</td>
    </tr>
</table>

Example: `https://(your unique Form.io project ID).form.io/`

## FormioAuthProvider

__.setForceAuth(bool);__


<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>bool</td>
        <td>Boolean</td>
        <td>Set to true if you would like the user to only have access to the login page until they are authenticated. Otherwise, set it to false.</td>
    </tr>
</table>

Example: `FormioAuthProvider.setForceAuth(true);`

__.setStates(anonState, authState);__


<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>anonState</td>
        <td>String</td>
        <td>The login state. <i>Defaults to "login.auth".</i></td>
    </tr>
    <tr>
        <td>authState</td>
        <td>String</td>
        <td>The state the user is redirected to after login. <i>Defaults to "home".</i></td>
    </tr>
</table>

Example: `FormioAuthProvider.setStates('auth.login', 'home');`

__.register(name, resource, path);__


<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>name</td>
        <td>String</td>
        <td>The name of your login template.

        <br /><br /> <i>NOTE: Make sure to add an (name).html file to the `views/user/` directory.</i></td>
    </tr>
    <tr>
        <td>resource</td>
        <td>String</td>
        <td>The resource that the login form is tied to. Set to null if you are tying the form to more than one resource. For example, if you had "employees" and "managers" logging in on the same form, you would set it to null. The form itself will confirm which resource the user is associated with.</td>
    </tr>
    <tr>
        <td>path</td>
        <td>String</td>
        <td>The url that the form will display when visible.</i></td>
    </tr>
</table>

Example: `FormioAuthProvider.register('login', 'user', 'login');`

<hr>

## Events

#### $scope.$on('rowView', function(event, submission){})
#### $scope.$on('submissionView', function(event, submission){})
#### $scope.$on('submissionEdit', function(event, submission){})
#### $scope.$on('submissionDelete', function(event, submission){})

<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>event</td>
        <td>String</td>
        <td>The event.
    </tr>
    <tr>
        <td>submission</td>
        <td>Object</td>
        <td>The result of the submission as a promise.</td>
    </tr>
</table>

## States

#### resource + 'Index'
This state contains the ng-formio-grid with all of the submissions. If you click the links inside the first column, it will take you to a tabbed template that will allow you to View/Edit/Delete that single submission.

Example: `$state.go('exampleResourceIndex')`

#### resource + '.view', resource + '.edit', resource + '.delete'
This state contains the submission that was clicked on and fired the rowView event. Now that access to the submission's id was given, the submission id must be passed in as a stateParam to the $state.go() method. The key in the stateParam method MUST be the name of the resource + "Id"

Example: `#### $scope.$on('rowView', function(event, submission){ $state.go('exampleResource.view', {"exampleResourceId" : submission._id}) })`<br><br>
Example: `#### $scope.$on('rowView', function(event, submission){ $state.go('exampleResource.edit', {"exampleResourceId" : submission._id}) })`<br><br>
Example: `#### $scope.$on('rowView', function(event, submission){ $state.go('exampleResource.delete', {"exampleResourceId" : submission._id}) })`
