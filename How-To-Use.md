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

## Membershipable

Include this trait in your `User` model to gain access to various methods. See the [API](API).

``` php
class User
{
    use \Atorscho\Membership\Membershipable;

    // ...
}
```