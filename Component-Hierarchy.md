## **Functional Component Hierarchy**

* Root
    * App
    * NavBar
    * MainPage 
    * Footer


## **NavBar**
* Components:
    * SessionButtonsContainer + SessionButtons (state: session)


## **HomePage**
* Components:
    * HomePageContainer + HomePage (state: HomePage)


## **Collection**

* CollectionIndexContainer (shows all collection)
    * Route: /#/collection
    * State: posts, users
    * Components: CollectionIndexItem
        * State: posts[:id], users[:id], ui


* ProfileIndexContainer (shows individual user collection)
    * Route: /#/users/:userId
    * State: posts, users
    * Components: 
        * CollectionIndexItem
        * State: posts[:id], users[:id], ui


* ImageShowContainer (shows individual image full size)
    * Route: /#/posts/:postID
    * State: post[:id], users[:id], ui


* ImageFormContainer (Upload image with description)
    * Route: /#/posts/new
    * State: errors.imageForm



## **Session**

* SessionFormContainer + SessionForm
    * Route: /#/login and /#/signup
    * State: errors.login



## **UsersSearch**

* UserSearchIndexContainer + UserSearchIndex
    * Route: /#/
    * State: ui
    * Components:
         * UserSearchIndexItem
         * State: none 
  



