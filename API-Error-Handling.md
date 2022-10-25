You can throw an error in API by returning `WP_Error`:

```php
// in WordPress

'callback' => function() {
  ...
  if ($something) {
    return new WP_Error('email_invalid', 'Your email is invalid');
  }
  ...
}
```

That `WP_Error` will trigger AxiosError in Vue. If you wrap the API call in `try-catch`, it will go to the `catch` block:

```js
// in Vue

try {
  const response = await api.post('/example', { id: 5 });
  ...
} catch (error) {
  console.log(error);
}
```

## Error Status

`0` **Network Error** - The server is down.

```js
{
  response: {
    status: 0,
    data: undefined
  }
}
```

`401` **Unauthorized** - Permission callback is not fulfilled.

```js
{
  response: {
    status: 401,
    data: {
      code: 'rest_forbidden',
      message: 'Sorry, you are not allowed to do that.'
    }
  }
}
```

`404` **Not Found** - Either Endpoint not found or Internet connection died.

```js
{
  response: {
    status: 404,
    data: {
      code: 'rest_no_route',
      message: 'No route was found matching the URL and request method.'
    }
  }
}
```

`500` **Bad Response** - The API returns `WP_Error` object.

```js
{
  response: {
    status: 500,
    data: {
      code: 'email_invalid',
      message: 'Your email is invalid 
    }
  }
}
```

## Okay Status

`200` **OK** - If you return anything other than `WP_Error`, it will have 200 status.

```js
{
  status: 200,
  data: {
    ... // the returned data from API
  }
}
```