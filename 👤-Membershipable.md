## Use the Trait

Include this trait in your `User` model to gain access to various methods.

``` php
class User
{
    use \Atorscho\Membership\Membershipable;

    // ...
}
```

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