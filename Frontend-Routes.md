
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



* ```notebooks/:.notebookId/notes/:noteId```
  * ```NoteSideBar```
    * ```TagNotebookSlider```
    * ```NotebooksIndex```
      * ```NotebooksIndexItem``` O/C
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



* ```/tags/:tag.title/notes/:noteId ```
  * ```TagSideBar```
    * ```TagNotebookSlider```
    * ```TagsIndex```
      * ```TagsIndexItem``` O/C
         * ```RemoveTagButton```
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







