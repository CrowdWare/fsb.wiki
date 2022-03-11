QML means the file was saved with **Q**t **M**arkup **L**anguage. This is a text file with a format very similar to JSON.  
The project itself is saved in the file `Site.qml`.  
You can find the menus in the file `Menus.qml`.  
Blog posts are placed in the `posts` directory.  

You can later store layout files in the `layouts` directory in order to either overwrite the standard layouts of the theme or to be able to use your own layouts. More on that later.  

You can later store HTML files in the `includes` directory, which you can insert as a template in a layout file. Theme include files can also be stored here, with which the theme include files are overwritten. More on that later.  

You can store files in the `content` directory, which then end up in the root directory of the target website. You can store PDF files here, for example, or in the case of Github pages, the CNAME file in which the domain name is stored.  

CSS (Cascading Style Sheets), JS (JavaScript), FONTS (typefaces) and graphics are stored in the assets directory.  

And last but not least, the web page is stored in the `docs` directory when it is generated. Here you can find e.g. the index.html file, which you can load into your browser with a double-click.  
You can adjust the path for the directory under Settings. For Github projects, it makes sense to create the docs directory one directory higher. `../docs`  

In the following Github repo you can see how we created the directory structure for our association:  
[https://github.com/CrowdWare/web](https://github.com/CrowdWare/web)  
There is a directory named **web** where the source files for the website project are located and on the same level there is the directory **docs** where the website was hosted.  
Under Github, Settings, Pages, we have now selected the **docs** directory from the master branch to host the website.  

![](http://fsb.crowdware.at/assets/images/pages.png)  