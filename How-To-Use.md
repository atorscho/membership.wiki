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
- `limit` - an indicator of group's maximum size
- `public` - whether anybody can join the group


### Granting & Losing Permissions

To add a new permission to the group, use the `Group::grantPermissions()` method:

``` php
// Permission model
Group::grantPermissions($permission);

// Array of Permission models
Group::grantPermissions([$permission, $permission2, $permission3]);

// Collection
Group::grantPermissions($permissions]);
```