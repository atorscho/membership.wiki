## Create a New Group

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

### Leaders

If you are familiar with vBulletin and its system of user group, you will understand this part.

If a group is `public`, a user may apply to it. And only a group leader has an ability to accept or reject applications to his group.

You have three methods for this feature. All three methods accept a user ID or a user model instance:
- `Group::addLeader($user)`
- `Group::removeLeader($user)`
- `Group::hasLeader($user)`