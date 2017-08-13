A Custom Control Class is a way of creating your own [Control Class](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Architecture-Overview#controlclass) instances. They can be used for inheritance when editing Controls in the [Control Properties Editor](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Control-Properties-Editor).

### Note on "Required"
Nothing in a Custom Control Class is required. A Control Property and nested Control Class is listed as required because that's how it will be listed when setting it in a Control.

### Scope
A Custom Control Class can have 2 scopes: Workspace and Project. You can learn more about how these 2 scopes are handled in exporting Projects [here](https://github.com/kayler-renslow/arma-dialog-creator/wiki/Project-Exporting#exporting-custom-control-classes).

#### Workspace
When a Custom Control Class is scoped to Workspace, it will be shared across all projects in the current Workspace. This means that if you edit it, it will be edited for every other project as well.

#### Project
When a Custom Control Class is scoped to the Project, it will be visible only to Project it was created in.