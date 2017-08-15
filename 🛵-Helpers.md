##### `is_logged_in(): bool`

Checks whether the current user is authenticated.

##### `is_guest(): bool`

Checks whether the current user is a guest.

##### `user(?string $attribute = null): User|string|null`

Get currently authenticated user instance or his attribute value.

##### `user_can(string $code, ?Model $model = null, string $userForeignKey = 'user_id'): bool`

Check whether the user has a given permission.

##### `user_is(int|string|Group $group): bool`

Check whether the user is assigned to a group.