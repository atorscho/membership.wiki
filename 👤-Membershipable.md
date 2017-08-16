## Use the Trait

Include this trait in your `User` model to gain access to various methods.

``` php
class User
{
    use \Atorscho\Membership\Membershipable;

    // ...
}
```

## Formatting the Name

This trait includes a custom accessor for formatting user's name:

``` blade
{{ $user->formatted_name }}
```

It uses user's primary group tags to format. If the user has no primary group, the accessor will simply return his name.

## API

##### `grantPermissions(array|Permission|Collection|string $permissions): void`

Grant given permissions to the user.

##### `losePermissions(array|Permission|Collection|string $permissions): void`

Remove given permissions from the user.

##### `hasPermission(string $permission, ?Model $model = null, string $userForeignKey = 'user_id'): bool`

Check whether the user has given permission.

##### `makeLeaderOf(int|string|Group $group): void`

Make the user leader of a group.

##### `isLeaderOf(int|string|Group  $group): bool`

Determine whether a given user is leader of the group.