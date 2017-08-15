## Creating a New Permission

To add a new permission, you need to provide `name`, `handle` and `type`:

``` php
Permission::create([
    'name' => 'Create an Article',
    'handle' => 'create',
    'type' => 'articles'
]);
```

## Retrieving a Permission

> To Do