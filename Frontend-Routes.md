Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component)

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`
* `/dashboard`
  * `PostCreationBar`
    * `Avatar`
    * `PostCreationItem`
  * `PostIndex`
    * `PostIndexItem`*
  * `DashboardSidebar`
    * `RecommendedBlogsList`
      * `RecommendedBlogListItem`
    * `Radar`
* `/blog/:userId`
  * `PostIndex`
    * `PostIndexItem`*
* `/blog/:userId/tagged/:tagId`
  * `PostIndex`
    * `PostIndexItem`*
* `/new/:postType`
  * `PostForm`
    * `PostFormHeader`
    * (post form body for relevant post type, e.g. TextPostFormBody for text posts)
    * `PostFormFooter`
* `/edit/:postId`
  * `PostForm`
    * `PostFormHeader`
    * `EditPostFormBody`
    * `PostFormFooter`
* `/reblog/:postId`
    * `PostFormHeader`
    * `ReblogPostFormBody`
    * `PostFormFooter`
* `/tagged/:tagId`
  * `PostIndex`
    * `PostIndexItem`*

*Anatomy of a `PostIndexItem`:
  * `PostIndexItem`
    * `Avatar`
    * `PostHeader`
    * `PostContent`
    * `PostFooter`
      * `PostControls`
      * `PostNoteIndex`
        * `PostNoteItem`
