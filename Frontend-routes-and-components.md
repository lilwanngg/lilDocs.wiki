Components will render onto the page as follows

* `Root`
  * `App`
    * `NavBar`
    * `main component`
    * `Footer`

The following components will be rendered in the `main component` section of the App

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/documents`
  * `DocumentForm` - start a new document
  * `DocumentIndex` - all existing documents
    * `DocumentIndexItem` - individual documents
* `/documents/:documentId/edit`
  * `DocumentForm`