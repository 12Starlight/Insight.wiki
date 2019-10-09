## **Frontend Routes**

:orange_book: Our components are organized as follows:


* `Root`
  * <kbd>App</kbd>
    * `NavBar`
    * (main component goes here)
    * `Footer`

:blue_book: The following routes, defined in <kbd>App</kbd>, will render components between `NavBar` and `Footer`.

* `/`
  * <kbd>Splash</kbd>
* `/login`
  * <kbd>SessionForm</kbd>
* `/signup`
  * <kbd>SessionForm</kdb>
* `/feed`
  * <kbd>PostIndex</kbd>
    * `PostIndexItem`
* `/users/:userId`
  * <kbd>ProfileComponent</kbd>
  * <kbd>PostIndex</kbd>
    * `PostIndexItem`
* `/Posts/new`
  * <kbd>PostForm</kdb>
* `/posts/:postId`
  * <kbd>PostShow</kbd>
* `/posts/:postId/edit`
  * <kbd>PostForm</kbd>