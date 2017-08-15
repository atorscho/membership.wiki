Like all Laravel packages, you have to require this one first:

```
$ composer require atorscho/membership
```

And then add the service provider to your `providers` array in `config/app.php` file:

``` php
[
    'providers' => [
        // ...
        Atorscho\Membership\MembershipServiceProvider::class
    ]
]
```

The `Membership` facade is registered automatically.