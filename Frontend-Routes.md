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
  * `DashHeader`
    * `PostCreationBar`
    * `PostCreationForm`
  * `PostIndex`
    * `PostWrapper`
      * `PostIndexItem`
      * `PostEditForm`
  * `DashboardSidebar`
    * `RecommendedBlogsList`
    * `Radar`
* `/dashboard/new/:postType`
  * `CreatePostForm`