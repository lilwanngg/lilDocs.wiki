`GET / root#root`

## `users`
* `POST /api/users(.:format) api/users#create` - creates a new user

## `sessions`
* `DELETE /api/session(.:format) api/sessions#destroy` - logout
* `POST /api/session(.:format) api/sessions#create` - login page

## `documents`
* `GET /api/docs(.:format) api/docs#index` - see all of logged in user's docs
* `POST /api/docs(.:format) api/docs#create` - create a new doc
* `PATCH /api/docs/:id(.:format) api/docs#update` - updating a doc
* `DELETE /api/docs/:id(.:format) api/docs#destroy` - deletion of an existing doc

## `permissions`
* `POST /api/docs/:id/edit(.:format) api/docs#edit` - create a new permission
* `PATCH /api/docs/:id(.:format) api/docs#show` - shows a specific document based on permissions
* `DELETE /api/docs/:id(.:format) api/docs#show` - shows a specific document based on permissions
 * im confused

## `comments & subcomments`
* `POST /api/docs/:doc_id/comments(.:format) api/comments#create` - creates a new comment
* `DELETE /api/docs/:doc_id/comments(.:format) api/comments#destroy` - deletes(resolves) a comment and attached children comments