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

* GET `/api/likes` - likes index page

* GET `/api/likes/:likeId` - like show page

* POST `/api/likes/` - create like

* PATCH `/api/likes/:likeId` - edit Like

* DELETE `/api/likes/:likeId` - delete like


# Follows
***

* GET `/api/follows` - follows index page

* GET `/api/follows/:followId` - follow show page

* POST `/api/follows/` - create follow

* PATCH `/api/follows/:followId` - follow edit

* DELETE `/api/likes/:likeId` - delete follow


