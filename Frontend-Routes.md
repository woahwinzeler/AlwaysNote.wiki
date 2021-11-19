
* ```/```
  * ```Splash```
    * ```loginLink```
    * ```signUpLink```

* ```/login```
  * ```loginForm```

* ```/signup```
  * ```signUpForm```

* ```/home```
  * ```Shelf```
   * ```NotebooksIndex```
     * ```NotebooksIndexItem```
   * ```CreateNotebook```
  * ```TagShelf```
    * ```TagsIndex```
      * ```TagsIndexItem```
   * ```CreateTag```
     * ```CreateTagForm```



* ```notebooks/:.notebookId/note/:noteId```
  * ```NoteSideBar```
    * ```NotebooksIndex```
      * ```NotebooksIndexItem``` (Can be open or closed)
        *  ```DeleteNotebookButton```
        * ```NotesIndex```
          * ```NotesIndexItem```
            * ```DeleteNoteButton```
            * ```CreateNoteButton```
            * ```ShowTag```
            * ```AddTagForm```
            * ```RemoveTag```
      * ```CreateNotebook```
    * ```ShowNote```
      * ```RichTextBar```



* ```/user/.id/tags ```
  * ```TagSideBar```
    * ```TagsIndex```
      * ```TagsIndexItem``` (Can be open or closed)
         * ```RemoveTagButton```
         * ```(on open)``
         * ```NotesIndex```
          * ```NotesIndexItem```
            * ```DeleteNoteButton```
            * ```CreateNoteButton```
            * ```ShowTag```
            * ```AddTagForm```
            * ```RemoveTag```
    * ```CreateTag```
      * ```CreateTagForm```
  * ```ShowNote```
      * ```RichTextBar```







