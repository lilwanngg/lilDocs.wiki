`GET / root#root`

## `users & documents`
* `POST /api/users(.:format) api/users#create` - creates a new user
* `DELETE /api/session(.:format) api/sessions#destroy` - logout`
* `POST /api/session(.:format) api/sessions#create` - login page
* `GET /api/docs(.:format) api/docs#index` - see all of logged in user's docs
* `POST /api/docs(.:format) api/docs#create` - create a new doc
* `PATCH /api/docs/:id(.:format) api/docs#update` - updating a doc
* `DELETE /api/docs/:id(.:format) api/docs#destroy` - deletion of an existing doc

## `document sharing`
* `GET /api/docs/:id/edit(.:format) api/docs#edit` - allows editing for a document based on permissions
* `GET /api/docs/:id(.:format) api/docs#show` - shows a specific document based on permissions

## `comments & subcomments`
* `POST /api/docs/:doc_id/comments(.:format) api/comments#create` - creates a new comment
* `DELETE /api/docs/:doc_id/comments(.:format) api/comments#destroy` - deletes(resolves) a comment and attached children comments