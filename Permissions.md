## Creating a New Permission

To add a new permission, you need to provide `name`, `handle` and `type`:

``` php
Permission::create([
    'name' => 'Create an Article',
    'handle' => 'create',
    'type' => 'articles'
]);
```

> The `handle` is automatically converted to the kebab-case.

## Retrieving Permissions

You can retrieve all permissions of a certain type:

``` php
Permission::findByType('articles');
```

Or a specific one using the dot notation:

``` php
Permission::search('articles.create');
```

You can access to permission's code using the custom accessor:

``` php
echo $permission->code; // 'articles.create'
```

> The attribute is appended to the JSON string.

## Assigning to Groups

A single permission can be assigned to a group.

``` php
// Group ID
$permission->assignTo(4);

// Model
$permission->assignTo($group);

// Group Handle
$permission->assignTo('admins');
```

Or retracted from a group:

``` php
// Group ID
$permission->retractFrom(4);

// Model
$permission->retractFrom($group);

// Group Handle
$permission->retractFrom('admins');
```

## Assigning to Users

A permission can be granted to an individual user.

``` php
// User ID
$permission->grantTo(3);

// Model
$permission->grantTo($user);
```

Or removed from a user:

``` php
// User ID
$permission->ungrantFrom(3);

// Model
$permission->ungrantFrom($user);
```