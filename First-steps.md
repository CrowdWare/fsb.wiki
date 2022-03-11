Now that you have started the application, we will create a new project.
Simply fill out the fields in the dialog. You can adjust the values ​​later under *settings* and re-select the theme under *appearance*.
By default, a directory is created for the project below the FlatSiteBuilder installation path with the page title.
`/home/[user]/FlatSiteBuilder/sources/[site title]`
After the project has been created, I advise you to move the entire directory in which the project was created to a different location on your hard drive.
You can then upload this directory completely to the cloud, for example on github.com, to secure it and also to publish it on github.pages in the case of Github.
After moving the directory, you can reload the project by clicking **Load** in the dashboard.

### Edit Content
To do this, switch to *content* in the navigation.  
In the working area you will now see a list of pages. In this case you will see an entry called Index.  
This is the landing page for your website.  
You can find the source file for this page at:  
`[ProjectPath]/pages/index.qml` See [Source Files](https://github.com/CrowdWare/fsb/wiki/Source Files)  

Double-click on the list entry or click on the edit element symbol to open the page editor.  

The page editor shows a few attributes, such as title and author and the content is divided into sections, rows, columns and modules.  
In addition, the menu for this page and the pattern can be selected.  
At the moment there is only one menu. For a page you actually choose the pattern **default** and for posts the pattern **post**.  More on this later, at [Multilingualism](https://github.com/CrowdWare/fsb/wiki/Multilingualism).  

### Sections
With sections we subdivide the page thematically. Each section should have a heading, and then text and images underneath.  
Sections can also be displayed in full width, for example to display a slideshow or to display a full width graphic, while the texts are placed in a more uniform fixed width frame.  

### Rows
A section can be divided into several rows. With a row the section is divided thematically.  

### Columns
A row can be divided into several columns.  
For example, you can display a graphic on the left and place text of the graphic next to it.  
You can select a column arrangement from 11 patterns in the *Insert Columns dialog*.  
Depending on the device on which the website is displayed, these columns then automatically adapt to the width of the device (responsible).  
If up to 4 columns are displayed on a desktop computer, you only see one column on a mobile phone and the other three columns are displayed one below the other.  

### Modules
As modules you can choose between Text (simple HTML and Javascript), Markdown (a very simple formatting language), an Image editor, a Carousel and various other modules that can be installed as plugins.  
In the further course we will use the Markdown editor, which, among other things, also makes it possible to use simple HTML.

### Markdown
In the markdown editor you can easily enter text that should be displayed on your website.  
If you want to display a word in **bold**, then you insert two asterisks '**' before and after the word.  
If you want to display a word *italic*, then you insert an asterisk '*' before and after the word.  
You can also mark the word with a double click and then click the corresponding button above the input field so that the respective asterisks are automatically inserted.  

The Link button inserts an example of a hyperlink (reference to another HTML file).  
The Image button inserts an example image.  
The Table button inserts an example of a table.  
The examples then only have to be adapted manually. For example, a complete URL (Internet address) should then be entered for the hyperlink. And for the image, a relative path should be entered to an image that is also on the same server or an absolute path (including https://) if the graphic is on a different server.  

If you want to display a heading, put a hash symbol '#' in front of the heading.  
Two hashes '##' are used for a subtitle and three hashes '###' for a sub-subtitle.  

You can find more details about Markdown here in the [Markdown Documentation](https://www.markdownguide.org/basic-syntax/)  
The Markdown editor also supports HTML.   
For example, if you want to highlight a text, you can do it like this.  

`<p class="lead">Lorem ipsum dolor</p>`  

Or you want to display a heading in red, then enter this as follows:  
`<h1 style="color:red">Welcome</h1>`  

You can find more information about HTML here: [https://www.w3schools.com/](https://www.w3schools.com/).  

### Graphics  
To embed graphics into the page, use the module named **Image**.  
There you either click on the displayed graphic or on the small button to the right of the input field for the path.  
In the dialog that follows, select a graphic file from your computer.  
You can then enter additional attributes for the graphic or close the editor by clicking on the close button.  
You can preview the page afterwards by clicking the **View Page** link.  
The alternative text field is displayed on the web page in place of the graphic if the user has blocked the display of graphics in their browser.  
The Title field is used to enter the text that should appear as tooltip, when the user moves the mouse over the graphic.  
A URL (Internet address) can be entered in the Hyperlink field, which the browser loads when the user clicks on the graphic.
Under Animation you can select how the graphic should be displayed or animated.  
For example, *BouncingEntrances* -> *Bounce In Left* moves the graphic into the screen from the left side of the screen.  
It's best to try all the options.  

### Layout
You can easily move all sections, rows, columns and modules to another place with the mouse (drag'n'drop).  
For example, if you only want to display a graphic that is currently displayed in full width on the screen, only on the first third of the page and enter text of the graphic to the right, then you can proceed as follows.  

Create a new row by clicking on **(+) Add row** below the graphic. Then click on **(+) Add column**
and select [1/3 2/3] in the column dialog. Now click on the image module (dark gray area), keep the mouse button pressed, pull the mouse down and release the mouse button as soon as the gray bar is over the left region of the new line and [(+) insert module] has been changed to [Drop Here]. If you did everything correctly, the image module is now in the left column of the new line and you can see in the preview that the graphic now only takes up a third of the space.  
This way you can move all elements.  

### Undo / Redo
If you have accidentally moved an element, you can undo it by clicking on the **Undo** button.