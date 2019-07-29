Components will render onto the page as follows

* `Root`
  * `App`
    * `NavBar`
    * `main component`
    * `Footer`

The following components will be rendered in the `main component` section of the App
* `/`
  * `nav bar`
  * `personal - go to lilDocs`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/documents`
  * `DocumentForm` - start a new document
    * `DocumentFormItem` - new & template documents
  * `DocumentIndex` - all existing documents
    * `DocumentIndexItem` - individual documents
* `/documents/:documentId`
  * `Page`
  * `Comments`
  * `Nav Bar`
  * `Editing Bar`
  * `Sign Out Button`
  * `Share button`