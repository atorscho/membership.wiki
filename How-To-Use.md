## Database Tables

This package installs several additional tables:

- `groups` - contains all groups
- `user_groups` - connects users to their groups
- `group_leaders` - contains group leaders (user IDs)
- `permissions` - contains all permissions
- `group_permissions` - connects permissions to groups
- `user_permissions` - connects permissions to users

## Facade

When registering the package's service provider in the `config/app.php` file, it automatically registers a new `Membership` facade alias.

It contains some helpful method shortcuts.

## Laravel Authorization (Gate)

The package also gives a possibility to register all permissions using Laravel's own authorization system (via the Gate class).

Just add this line to your `AuthServiceProvider::register()` method:

``` php
\Membership::registerGatePolicies();
```

This way you can use Laravel's native `@can`, `@cannot` Blade directives, as well as `Gate::authorize()` and others.

## Groups

To create a new group you need to provide at least one field: `name`.

``` php
Group::create([
    'name' => 'Premium Members'
]);
```

The `handle` is filled automatically using the kebab-case (`premium-members`).

At the moment a group has these columns:
- `name` _(required)_
- `handle`
- `open_tag` - e.g. `'<span style="font-weight: bold; color: mediumpurple">'`
- `close_tag` - e.g. `'</span>'`
- `limit` - an indicator of group's maximum size. 0 disables the limit. Use `Group::limitExceeded()` method.
- `public` - whether anybody can join the group

### Formatted Name

To get group's formatted name using its `open_tag` and `close_tag` columns, use the custom accessor:

``` blade
{{ $group->formatted_name }}
```

> The accessor is also appended to the JSON string (using the `$appends` property).

### Granting & Losing Permissions

To add a new permission to the group, use the `Group::grantPermissions()` method:

``` php
// Permission model
$group->grantPermissions($permission);

// Array of Permission models
$group->grantPermissions([$permission, $permission2, $permission3]);

// Collection
$group->grantPermissions($permissions]);
```

The same way you can remove permissions from a group, using the `Group::losePermissions()` method:

``` php
// Permission model
$group->losePermissions($permission);

// Array of Permission models
$group->losePermissions([$permission, $permission2, $permission3]);

// Collection
$group->losePermissions($permissions]);
```

### Assigning & Retracting Users

You can assign a user to a group using the user ID or the user model instance:

``` php
// User ID
$group->assign(2);

// Model
$group->assign($user);
```

For removing a user from a group, it is the same:

``` php
// User ID
$group->retract(2);

// Model
$group->retract($user);
```

## Permissions

