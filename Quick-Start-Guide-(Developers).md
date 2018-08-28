*Note*
*This information is valid mainly for version 1.0.8*

**These are some advices so you can start acting with the code quickly**.

The site view is structured in the following parts:

- Top head
- Nav bar
- Left column
- Right column
- Central content
- Bottom

That parts code would be found in files at [includes/documentparts](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/) folder. The central content would change but the others are fixed. So for the central content there isn't a unique file but several ones. The central content elements would be at [includes/templates](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/) folder.

To master the code we have splitted the page in files. Some files just give a document layout, like for example: three columns. And then get some other files into those columns through out the `include` directive (php).

Some page content filling comes after the achievement of some previous actions. Thats why you would find `webuser.addEventListener("xxxx", function...` some times in files bottom script at [includes/documentparts](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/) folder.

Some elements are loaded through out `refreshChildreview` or `refreshView` methods. That methods get a container (Dom element of the web page) and a template (file) and then fill the container with the template performing also the actions commanded in the template.

Index.php is the beginning file. Files at documentparts and templates folder are just ".php" but actually most of then doesn't have any php command.

Templates are been used to fill page elements. Templates can stand alone in different files or can come inside other files. However templates are handled before producing any output. Templates can be located inside other templates as well.

Scripts at templates are executed at loading time, that would mean that they are executed secuently and that the elements they can refer must be above them because bellow elements are still not loaded at the document. 

You would find `thisNode` and `thisElement` vars several times at the templates scripts. "thisNode" is a javascript object that usually contains the information to fill in with (or it is a parent of it) and it is related to a database record (row from a Table). And "thisElement" is (refers) a Dom element that is the element above the "script" element.

Next: [Developers Manual (Advanced)](./Developers-Manual-(Advanced))

Previous: [Frequently Asked Questions](./Frequently-Asked-Questions.md)
