# What Problem Does it Solve?

In CRUD apps, testing code that talks to a database is a frequent problem. The usual solution is to simply mock any calls to repositories like so:

```php
public function test_it_creates_a_user()
{
    $userRepository = mock(UserRepository::class)
        ->shouldReceive('insert')
        ->with('user123')
        ->once()
        ->andReturn(true);

    $userCreator = new UserCreator($userRepository);
    $userCreator->create('user123');
}
```

While this works, there are issues with the approach:

1. The test is too aware of the implementation details of the `create` method, resulting in brittle tests. For example, renaming the `insert` method and the call to it would cause the test to fail, even though the code itself still works.
2. On the flip side, the mock means the test is no longer testing the contract of UserRepository, but a mocked version of it. If, for example, the `insert` method was renamed but the call to it from `UserCreator` was *not* updated, the test would still continue to pass. This means the test gives a false sense of confidence.
3. It's not immediately clear what the test is doing as there's no explicit assertion.
4. A heavier use of mocking leads to tests that have the majority of lines dedicated to setting up mocks, followed by 1 or 2 lines for acting and asserting, making them hard to understand.

The alternative? Let the test hit the database:

```php
public function test_it_creates_a_user()
{
    $userCreator = new UserCreator(new UserRepository());
    $userCreator->create('user123');

    self::assertDatabaseContainsEntity(User::class, ['username' => 'user123']);
}
```

1. We no longer care about the implementation details of `UserCreator`, only the contract of the `create` method aka its input and output. We only care that the user is created in the database, regardless of *how* the method does it.
2. We're now testing the real behaviour between `UserService` and `UserRepository`. If the test passes, we can be confident it will work in production.
3. It's got a clear assertion, so it's now more obvious what the test is doing.
4. There's little to no setup code.

Convinced? Well, let's [get started](https://github.com/jonnyynnoj/fabrica#installing).