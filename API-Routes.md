## Auth
- [POST] /api/auth/signup - Sign up a user
- [POST] /api/auth/login - Log in a user
- [GET] /api/auth/logout - Log out a user

## Users
- [GET] /api/users - Get all users
- [GET] /api/users/<user_id> - Get one user
- [PUT] /api/users/<user_id> - Edit user's information
- [DELETE] /api/users/<user_id> - Delete a user

## Drawings by all users
- [GET] /api/drawings - Get all drawings
- [GET] /api/drawings/<drawing_id> - Get a specific drawing

## Drawing by specific user
- [POST] /api/users/<user_id>/drawings - Create a drawing for a user
- [GET] /api/users/<user_id>/drawings - Get all drawings by a user
- [GET] /api/users/<user_id>/drawings/<drawing_id> - Get a specific drawing by a user
- [PUT] /api/users/<user_id>/drawings/<drawing_id> - Edit a specific drawing by a user
- [DELETE] /api/users/<user_id>/drawings/<drawing_id> - Delete a specific drawing of a user

## Favorites
- [GET] /api/users/<user_id>/favorites - Get all favorite drawings of a user

## Comments
- [POST] /api/drawings/<drawing_id>/comments
- [GET] /api/drawings/<drawing_id>/comments
- [GET] /api/drawings/<drawing_id>/comments/<comment_id>
- [PUT] /api/drawings/<drawing_id>/comments/<comment_id>
- [DELETE] /api/drawings/<drawing_id>/comments/<comment_id>




