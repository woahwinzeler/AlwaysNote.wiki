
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



* ```notebooks/:notebookId/notes/:noteId```
  * ```NoteSideBar```
    * ```TagNotebookSlider```
    * ```NotebooksIndex```
      * ```NotebooksIndexItem``` 
        *  ```DeleteNotebookButton```
        * ```NotesIndex```
          * ```NotesIndexItem``` -- DeleteNoteButton, CreateNoteButton, AddTagForm, RemoveTag
            * ```ShowTag```
      * ```CreateNotebook```
   * ```ShowNote```
     * ```RichTextBar```



* ```/tags/:tag/notes/:noteId ```
  * ```TagSideBar```
    * ```TagNotebookSlider```
    * ```TagsIndex```
      * ```TagsIndexItem``` 
         * ```RemoveTagButton```
         * ```NotesIndex``` 
          * ```NotesIndexItem```  -- DeleteNoteButton, CreateNoteButton, AddTag, RemoveTag
            * ```ShowTag```
    * ```CreateTag```
      * ```CreateTagForm```
  * ```ShowNote```
      * ```RichTextBar```







