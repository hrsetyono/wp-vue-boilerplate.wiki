We will learn how to create a custom API endpoint in WordPress.

## PUBLIC API

Everyone can access it without login.

```php
// GET https://mysite.com/wp-json/my/v1/example-get/:id

register_rest_route('my/v1', '/example-get/(?P<id>\d+)', [
  'methods' => 'GET',
  'permission_callback' => '__return_true',
  'callback' => function($params) {
    $id = $params['id'];
    return "You passed in ID: {$id}";
  }
]);
```

## PRIVATE API

This API will be rejected if you didn't pass in the access token via `Authorization` Header.

```php
// POST https://mysite.com/wp-json/my/v1/example-post/:id

register_rest_route('my/v1', '/example-post/(?P<id>\d+)', [
  'methods' => 'POST',
  'permission_callback' => function() {
    return is_user_logged_in();
  },
  'callback' => function($request) {
    $params = $request->get_params($request);
    $params = wp_parse_args($params, [
      'id' => 0,
      'data1' => 'default value',
      'data2' => 'default value',
    ]);

    // You can use get_current_user_id() if needed
    // It will detect the Authorization header to see who is logged in.

    return $params;
  }
]);
```

You can also limit which role are allowed to access:

```php
'permission_callback' => function() {
  return current_user_can('activate_plugins'); // only allow Admin
}
```

## Access Token

After login, you will get an Access Token. WordPress will know which User is accessing the API if you pass the token in Header like this:

```
Authorization: Bearer InsertAccessTokenHere
```

Check out [`/src/helpers.js`](https://github.com/hrsetyono/wp-vue-boilerplate/blob/main/src/helpers.js) where we implement this.

## ⚠️ WARNING: Permission != Validation

A User with "Author" role should only be able to edit his/her own posts. But in API callback, they can edit everyone's post!

```php
'callback' => function($request) {
  $params = $request->get_params($request);

  // This works on everyone's post, NOT GOOD!
  wp_update_post([
    'ID' => $params['id'],
    'post_title' => 'Just Edited!',
  ]);
}
```

That means we need to manually add a conditional like this:

```php
'callback' => function($request) {
  $params = $request->get_params($request);
  $current_user = wp_get_current_user();

  $is_not_author = $post->post_author !== $current_user->ID;
  $can_edit_others = current_user_can('edit_others_posts');

  // If not author OR cannot edit others
  if (!$is_not_author || !$can_edit_others) {
    return new WP_Error('edit_not_allowed', 'You are not allowed to edit other\'s post');
  }

  wp_update_post([
    'ID' => $params['id'],
    'post_title' => 'Just Edited!',
  ]);
}
```