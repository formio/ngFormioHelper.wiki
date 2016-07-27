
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

  - **FormioAuthProvider** - This allows you to register the authentication login pages and provide the authenticated and anonymous states.
    ```
.config(function(FormioAuthProvider) {

    // Set the base url for formio.
    FormioAuthProvider.setStates('auth.login', 'home');
    FormioAuthProvider.setForceAuth(true);
    FormioAuthProvider.register('userLogin', 'user', 'user/login');
    FormioAuthProvider.register('customerLogin', 'customer', 'customer/login');
    ```

  - **FormioAuth** - You need to run the **init()** method in order to initialize all of the authentications.
    ```
.run(function(FormioAuth) {

    // Initialize the Form.io authentication provider.
    FormioAuth.init();
    ```
