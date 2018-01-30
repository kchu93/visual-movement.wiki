# Frontend Routes
***

* `/login`

* `/signup`

* `/` - homepage // image index

* `/user/:userId` - user's profile

* `/image/new` - post a new image

* `/image/:imageId` - image show 

* `/image/:imageId/edit` - tentative route for changing description or location 


users

* GET `/api/users` - user show page

* POST `/api/users` - user sign up


'session'

* 'POST `/api/session`' - log in

* 'DELETE `/api/delete`' - log out


# images
***

* GET `/api/images` - image index page

* GET `/api/image/:imageId` - image show page

* POST `/api/image/` - create image

* PATCH `/api/image/:imageId` - tentative - image edit page

* DELETE `/api/image/:imageId` - remove image


# Likes
***

* GET `/api/likes` - image index page

* GET `/api/likes/:likeId` - image show page

* POST `/api/likes/` - create image

* PATCH `/api/likes/:likeId` - tentative - image edit page

* DELETE `/api/likes/:likeId` - remove image


# Follows
***

* GET `/api/follows` - image index page

* GET `/api/follows/:followId` - image show page

* POST `/api/follows/` - create image

* PATCH `/api/follows/:followId` - tentative - image edit page

* DELETE `/api/likes/:likeId` - remove image


