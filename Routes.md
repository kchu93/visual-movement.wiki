# Frontend Routes
***

* `/login`

* /signup

* /feed - homepage // image index

* /user/:userId - user's profile

* /image/new - post a new image

* /image/:imageId - image show (should i nest this under a user?)

* /image/:imageId/edit - tentative route for applying filters to images


users

* GET /api/users - user show page

* POST /api/users - user sign up


'session'

* 'POST /api/session' - log in

* 'DELETE /api/delete' - log out


# images
***

* GET /api/images - image index page

* GET /api/image/:imageId - image show page

* POST /api/image/ - create image

* PATCH /api/image/:imageId - tentative - image edit page

* DELETE /api/image/:imageId - remove image
