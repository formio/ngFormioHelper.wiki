The __FormioResource__ provider allows you to register your Form.io Resources so that all of your UI Router CRUD states will be registered for you. In almost every case, a __FormioResource__ will be registered for any **Resource** you have within your Form.io project. For example, if you create a **Customer** Resource within your Form.io project, a new __FormioResource__ will be registered to represent the CRUD operations for that Customer within your application.

For every resource registration, there are 5 main states that you need to be concerned with when working with the __FormioResource__ provider.

 - __Index__: This is the view which shows all of the submissions for a Resource within Form.io. This view by default is provided by the [ngFormioGrid](https://github.com/formio/ngFormioGrid) library.
 - __Create__: This state is the "C" in CRUD which is used to create a new resource record (also called Submission in Form.io). This will render the form for that resource.
 - __Abstract__: This state is used as the resource instance container for the __Read__, __Update__, and __Delete__ states. It provides the overarching controller which loads the resource instance and provides that resource instance to all of the sub states. This is a UI Router **abstract** state, which means you cannot actually navigate to this state, but rather just serves as the container for the Read, Update, and Delete states within it.
 - __Read__: This state provides the "view" of the resource submission.
 - __Update__: This state provides the means to update the resource submission.
 - __Delete__: This state provides the ability to delete the resource submission.

## Resource Registration
After you have created a Resource within your Form.io project, the first task will be to bring in that Resource into your application. This can be done by "registering" that resource within your application using the __FormioResource.register__ method as follows.

__FormioResource.register(name, url, options)__
<table>
    <tr>
        <th>Name</th>
        <th>Type</th>
        <th>Description</th>
    </tr>
    <tr>
        <td>name</td>
        <td>String</td>
        <td>The name of the resource you created and wish to represent within your application. Example: For a **Customer** resource, this would probably be 'customer'</td>
    </tr>
    <tr>
        <td>url</td>
        <td>String</td>
        <td>The URL to the Resource form within Form.io. Example: https://myproject.form.io/customer</td>
    </tr>
    <tr>
        <td>options</td>
        <td>Object</td>
        <td>The options for this provider as follows.
          <table>
            <tr>
              <th>Property</th>
              <th>Description</th>
            </tr>
            <tr>
              <td>title</td>
              <td>The title to show for the resource within the Abstract view.</td>
            </tr>
            <tr>
              <td>base</td>
              <td>The UI Router state that is the parent to this resource. This is handy for representing nested resources.</td>
            </tr>
            <tr>
              <td>parent</td>
              <td>The name of the parent resource.</td>
            </tr>
            <tr>
              <td>parents</td>
              <td>The names of all the "parent" resources for this resource. These are not UI router states, but rather just the names of the resources which are parents.</td>
            </tr>
            <tr>
              <td>alter</td>
              <td>An object of alter handlers. See [Altering states](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#altering-states) below</td>
            </tr>
            <tr>
              <td>defaultValue</td>
              <td>The default value to provide to the Submission when creating a new resource in the Create state.</td>
            </tr>
            <tr>
              <td>endpoint</td>
              <td>A custom endpoint to retrieve data for the Abstract state. Good for integration with external systems.</td>
            </tr>
            <tr>
              <td>templates</td>
              <td>Overrides to the templates provided to each main state. See [Overriding Templates](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#overriding-templates) below.</td>
            </tr>
            <tr>
              <td>controllers</td>
              <td>Overrides to the controllers provided to each main state. See [Overriding Controllers](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#overriding-controllers) below.</td>
            </tr>
            <tr>
              <td>query</td>
              <td>The query parameters to add to the UI Router states. See [UI Router Query Params](https://github.com/angular-ui/ui-router/wiki/URL-Routing#query-parameters)</td>
            </tr>
            <tr>
              <td>params</td>
              <td>An object for the params to pass to each state for UI Router states. See [Adding state params](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#adding-state-parameters) below.</td>
            </tr>
            <tr>
              <td>data</td>
              <td>An object for the data to pass to each state for UI Router states. See [Adding state data](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#adding-state-data) below.</td>
            </tr>
            <tr>
              <td>breadcrumb</td>
              <td>Adds a breadcrumb (thanks to [Angular BreadCrumb](https://github.com/ncuillery/angular-breadcrumb) to the Resource. See [Adding Breadcrumbs](https://github.com/formio/ngFormioHelper/wiki/FormioResource-Provider#adding-state-breadcrumbs) below.</td>
            </tr>
          </table>
        </td>
    </tr>
</table>

## Overriding Templates
TO-DO

## Overriding Controllers
TO-DO

## Altering States
TO-DO

## Adding State Parameters
TO-DO

## Adding State Data
TO-DO

## Adding State Breadcrumbs
TO-DO