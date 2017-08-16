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

## Configuration

Make sure you publish and adapt package's configuration to your needs:

```
$ php artisan vendor:publish --provider="Atorscho\Membership\MembershipServiceProvider" --tag="config"
```

## Laravel Authorization (Gate)

The package also gives a possibility to register all permissions using Laravel's own authorization system (via the Gate class).

Just add this line to your `AuthServiceProvider::register()` method:

``` php
\Membership::registerGatePolicies();
```

This way you can use Laravel's native `@can`, `@cannot` Blade directives, as well as `Gate::authorize()` and others.

## Seeder

There is also a seeder with sample data to give you an example of how you can use this package.

```
$ php artisan db:seed --class="Atorscho\Membership\DefaultSeeder"
```