
# API- Routes
This website uses the following api routes. 

## Session/User

* Unregistered users can login, signup, and then logout. 
  * GET /api/session
  * POST /api/session
  * POST /api/users
  * DELETE /api/session

## Photos
*  Logged in users can post, edit, delete, and read a photo
   * GET /api/photos/:id
   * GET /api/photos/home
   * POST /api/photos/new
   * DELETE /api/photos/:id
   * PUT /api/photos/:id/edit

## Comments
* Logged in users can post, delete, and get comments.
  * GET /api/photos/:id/comments
  * POST /api/photos/:id/comments
  * DELETE /api/comments/:id

## Favorites 
Currently still in progress!

## Albums
Currently still in progress!

