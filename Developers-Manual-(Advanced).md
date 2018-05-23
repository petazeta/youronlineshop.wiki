**This work is still in progress...**

## 1. Introduction

The YOS software comes with [FRESHHH](https://sourceforge.net/p/hierarnodesys/) engine. This system is a framework for developing web applications. It enforces Ajax, ORM, nested elements, templates and content loading through JSON transfers.

## 2. The templates hit

This code is a lot about templates. You will find templates several times at the code. Tag "template" is used and its content has to do with the document layout, database elements related to the contents and with the Dom element behavior. That's a great thing so yo can manage the programming work flow by modules. Another great thing of the soft is that you don't need to touch the back-end (php) to create or modify the application. Everything you need is made at the front-end (javascript/browser). Once the web is loaded by the browser there is no reason to connect to the server (back-end) again except to make database requests. And those are made hidden through Ajax so user didn't even notice about it. The result is a web that behaves like a desktop aplication. Data transfers between front and back end are in JSON format.

Lets see an example:

["domelement" template at includes/documentparts/menus.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/menus.php)

Lets look just at the **template id="domelementtp"**, this is the template that is been used to show each "paragraph" when some menu is actived. That is at the central content of the page.

The main subject here is about the empty "div" element. The "div" inner content is filled in with the proper content: `thisNode.properties.innerHTML` or with a default value that comes when the content is void: `labelsRoot.getNextChild...`.

The code bellow `<div class="btinside"...` has to do with the administration area and makes the div content editable for web administrator.

Looking at the template we notice that there are code bellow the div attribute in a script element. This is the common way to insert javascript code in a templete.

At the script you will notice two vars that are: **thisElement** and **thisNode**. "thisElement" refers to the actual element, that is, the "div", and t"hisNode" refers to the "javascript object" that contains the database information (text content) to fill the dom element with.

"thisElement" and "thiNode" are present serveral times. You will be familiar with this two variables. While "thisElement" is just a dom element, that is, an element of the web page, "thisNode" is a "javascript object": a object that keeps the content (information that comes from the database). "thisNode" is therefore something that must have being managed in advance to fill it with the database content.

## 3. The data node structure and the template system

Javascript objects are used here as nodes that contains information. The node structure is like a tree: there is a root and then branches. It is similar to the Dom structure but meanwhile the Dom has to do just with the document view, our node structure will deal with data. That may increase the level of complexity of the tree. Now, parents can't have just any node as a child but for example: a node parent "user", will not have childs like "items". "Orders" will have childs like "items" and "users" could have childs like "orders".

To find out which parents comes with which children there is a relationships definition. Each relationship brings a table parent with its table children.

At the node structure the "relationship" becomes a node object as well but it will not contain the data. It will be the link. For example, the database table users will have relationships with database table addresses and database table users_types. When we load one user we can load its relationships also, and the children from that relationships will be the addresses of that user and its user_type.

Lets see a code that shows the menus navigation bar and show the menus pages:

[includes/documentparts/menus.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/menus.php)

The menus are in the database table "domelements".

Several web content is in that table. And it is organized in a tree way. So we can navigate through the tree to get the purposed content. Lets try to do it by [DbManager Demo](http://youronlineshop.sourceforge.net/dbmanager/demo/). Check elements at the table "domelements". The menus the path is:

domelements -> root -> texts -> nav

Lets come to the code again. The file content purpose is displaying the menus nav, displaying their content when clicking at some menu and adds the administration buttons when web administrator logs in.

Templates are at the front (top) of the file cause we want to enssure they are loaded before the script runs. In this case as the script doesn't run immediately the position doesn't really matter. Lets look at the code.

The first thing is the "nav" element. This will be the container of the menus.

Then, there are the templates "mentp" and "domelementtp". after that it is the "script". Lets look at it. It isn't inside any template, for so it is executed on page loading. The first line is `webuser.addEventListener...` and the arguments are `loadses` and a function. We are saying that the function should be executed when the user session is loaded. That allows the program to get allways the correct webuser information.

The first thing to do is getting the menus root element. "domelements" root and "texts" has been previously loaded at index.php. So we must go through "texts" branch and load the "nav" element. Then we will load the menus.

That is peformed by the next lines:
```
  var menusroot=domelementsroot.getNextChild({name: "texts"});
  var myrel=menusroot.cloneRelationship();
  myrel.loadfromhttp({action:"load my children"}, function(){
    menusroot=this.getChild({name: "nav"});
    var myrel=menusroot.cloneRelationship();
    myrel.loadfromhttp({action:"load my children"}, function(){
```

The scheme of the menus is:

<pre>
               domelements  domelements
(name:"nav")  (parentTable childTable)
node parent ---> node realtional ---> node child1 (name: "Menu 1")
                                 ---> node child2 (name: "Menu 2")
</pre>

So we got the menus now. Menus are children of "nav" object. 

Lets skip next lines till `this.refreshChildrenView...`. "refreshChildrenView" method is taking a container (first arg) and then the template and gets a template for each child (menu) load the template with the child object data and then append the templates to the documents inside the container.

Then we got the menus thing done. Lets take a look at the relational node structure. You should have figured out how it is already. But Lets make it clear.

Nodes objects are linked between them throughout a relational node named **NodeFemale**. Parent and child nodes form them are named **NodeMale**. The relational nodes hold children while the normal ones hold relationships. From a relationship between a "maleNode" and a "femaleNode" comes the children.

Lets see the scheme:

<pre>
					 NodeMale                       (partnerNode)
					    |
        (relationships) 	  ------------------------                   ^
				  |                      |
			      NodeFemale            NodeFemale          (parentNode)
				  |                      |
	   (children)       -----------           ------------               ^
			    |         |           |          | 
			NodeMale   NodeMale    NodeMale   NodeMale      (partnerNode)
			    |         |           |          |
 (relationships)         ------     ------      -----      -----             ^
	      NodeFemale |    |     |    |      |   |      |   |        (parentNode)
   (children)           ---  ---   ---  ---    ---  ---   ---  ---           ^
               NodeMale | |  | |   | |  | |    | |  | |   | |  | |      (partnerNode)

</pre>

Object nodes of type male will have relationships and female nodes will have children. And at the oposit way: male nodes will get to parentNodes and female ones will get to partnerNodes. This is the terminology used for the node structure.

**To start loading an element (node) we get the father and mother and then we can load it through out that relationship**.

An important point is `loadfromhttp` method. It is called to get some node data. In our script it is taken the node children.

Another ne is `refreshChildenView` that we have mention above. At our script there is a third argument that is a function. That is an optional argument and we can pass it to execute it just after the refreshing. In this case we are clicking first menu to show its contents. That is because when we load the page we want to have an init page information: the first menu.

## 4. The template system

Lets look at the templates code at:

[includes/documentparts/menus.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/menus.php)

First, there is the menu template "menutp". At the template the first we get is a "span" element. That is the wrapping thing of the menu. It has the class "adminlauncher adminsinglelauncher". Those classes purpose is to enable administration buttons to show at mouseover at the menu.

After that it is the "a" element that will be the actual menu element. It will contain the menu name in the textContent. To do so is the script below. As we have noticed before there are two ways of introducing scripts at the templates. One is by the data-js attribute and the other through a "script" element. The script element should come immediately after the actual element we refer to. *So don't locate the script incorrectly inside of the dom element (in this case the "a" tag), that will produce errors*. We have chosed to put it outside so the filling up of the element don't overwrite the script element. That wouldn't have any efect to the script anyway but could disallow it to be executed later on.

The script first line is for filling in the menu with the proper content, that is, the menu name. As we have told if the name is void we will show some text instead of it to notice the element is void.
Second line we pass over, then there is the onclick event. When click at the menu a document will be shown. That is done by the code at the bottom: `elements.refreshChildrenView...` Method **refreshChildrenView** is crucial. It will be instanced several times to append a list of elements, in this case, the paragraphs of the documents.

Then there is a div and a script, we let these two for later. The wrapper span is closed and so the template.

The next template is that we have already seen at the Introduction section, it is the paragraph element for the document. Notice there is data-js instead an script, so both solutions are valid.

There is a difference between the "data-js" attribute and the "script" element that should be mentioned. The "datajs" attribute is executed in advance (at the "setView" method is executed) meanwhile the script is executed after when the template element is inserted in the dom. That is an adventage sometimes for the data-js so we don't need to insert the element in the dom, and sametimes we don't need to do it, for example when we want fulfill a form with the node data before making a database request. We send the form to the request without inserting it to the dom.

>**Tip:** We can re-execute some of the scripts inside a template. That is made by calling `setView`. In case of a data-js script the argument will be the dom element and for a "script" the argument should be the script.

There are template files are at the includes/templates folder and others inside the files at includes/documentsparts folder. We have chosed to put them as close as possible to the place they will be renderized.

The page document begins at index.php and loads parts that are located at includes/documentparts folder. Only files that can be directly accesed for http request should be at the root folder. The rest are located in inside folders.

We will get more about the document page at the Index.php section.

## 5. The node object

As you should have noticed, until now we haven't mentioned any php code. That is the greate thing of YOS, that you could do everything at the front end, no need to worry for the back end. The back end is generally utilized to send request of nodes, and that code is almost the same for any app we want to make.

The node object definition is:

[includes/javascript/nodes.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/nodes.js)

**Node properties:**

- properties

- parentNode, partnerNode

- children, relationships

**Node methods:**

- setView method

The setView method comes from a node: node.setView and its argument is a dom element. node.setView(domelement) will perform the actions at the inside scripts at the domelement. If the dom element is still a template (that is hasn't been rendered at the document, it is not in the document dom) some actions don't have effect till the node will be append at the page document.

This method is mostly used to fulfill the requester form (the one that holds the parents of a node) to request some database actions: load children, remove child x, update child x, add new child (database row), etc...

This is the generic form:

[includes/templates/formgeneric.php](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/formgeneric.php)

As you see the actions are fulfilling the json input with the parents node (json formated).

### refreshView method

Comes from a node and gets the container and the template: node.refreshView(container, template). So it append the template at the dom position inside the container (removing container children first) and perform the actions planned at the template.

### refreshChildrenView method

Similar to refreshView but it is called by a NodeFemale node. It appends one template for each child element. Each template is fulfilled with the child data or whatever actions are planned at the scripts of the template.

### loadfromhttp method

Sends the form and load the resulting json objet at the actual node: node.loadfromhttp. The arguments are the form (fulfilled with the node information) and optionally a function to execute after the request.

### load and loadasc methods

These methos copy the data from a node inside anoter. Meanwhile load inserts the data of the descendent nodes loadasc insert the data for the ascendent ones. There is an example of it at:
[includes/templates/formgeneric.php](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/formgeneric.php)
"loadasc" function allows a number argument that will limit the number of ascendent nodes loaded.

### addEventListener method (removeEventListener)

This is to add some kind of action (function) when a event happends. node.addEventListener(eventname, function). The event should have happened at the specific node that calls the method not any other.

removeEventListener(event, id) will remove some listener.

### getRelationship and getChild methods

The first one is for NodeMale to get one of its relationship by giving the name of the relationship and the second for the NodeFemale to get one if its children by giving also the name (or some other property).

## 6. The index.php.

[index.php](https://github.com/petazeta/youronlineshop/blob/master/index.php)

The index.php file is the one where everything begins. So we must look at it carefully. Looking at the body we first vew the inclusion of the templates. We include them at first so there will be accesible for the program. Then two templates are append at the body. These are tow forms that are generic and will be used as a recurse at the database requests.

[includes/templates/formgeneric.php](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/formgeneric.php)

The code action at the form is to set the input value to the node and its parents. So with this information we will be able send a request to load the node children or to modify the node at the database.

Next action is laoding the data tree of websections and its asociated domelements. With that information we will be able to fill some elements of the document. Next we show an advert messenge to notice we are loading crucial information so nothing will work till this action is done. Then we add a listener to the loading procedure at websectionsroot to hide this advert.

The myalert var is created so we will be able to reuse it to prompt new messanges or we will create new Alert objects. The alert object definition is at the [includes/javascript/alert.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/alert.js) script.

Then the webuser var is created. This var will stand for all the sesion. And we will use it to check information about the user, mostly if the user is web administrator or order administrator.

We add a listener for when user is logged and then define which page is loaded.

That is all about that script at index.php. Then is comming the document definition. There will be some parts loding with the php include directive. That is to

Lets see about them.

## 7. The rest of the document

### top.php

Following in secuence we have at index.php the inclusion of top.php:

[includes/documentparts/top.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/top.php)

This hasn't any code, just the inclusion of another files. The last one inclusion is menus.php that we have already discussed about. The others are "toph1.php" and "toph2.php". Those are the title and subtitle of the page. Lets see them:

### toph1.php and tph2.php

[includes/documentparts/toph1.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/toph1.php)

We see three elements: One is the "div" at the beggining, the next one the "template" and the last one is the "script". The script isn't inside any template so it will be executed on page loading. Lets look at it.

websectionsroot is a global variable. We have loaded first at index.php so it contains information to fill elements of the page. What we are doing is getting the information that comes at the "top heading 1" element (page title) and then fill the template to insert inside the div. That is what headtt.refreshView... does.

Now lets look at the template. The script bellow the "h1" element set the "h1" textContent to that of the property innerHTML of the data node. That property refers to the column so named of the table row selected at the script through the tree search performed with getRelationship and getChild. You can check the "dbmanager" aplication and surf throgh websections to find the same result.

At the template there is bellow a div element and its correspondent associated script. That is to include the administration elements (the pencil) when user is web admin.

toph2.php is the same as toph1 just change the table row element. Note that we are tolking about the database row to make it clear the procedence of the information but actually that data has been already loaded at index.php so what we are accessing is the copy of the database in our node sctructure.

Extension .php at toph1 and toph2 could be omited as there is no php instructions at the document. We just keep the extension all the time just in case.

### middle.php

[includes/documentparts/middle.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/middle.php)

It is the next inclusion at index. It has some document parts and the inclusions of more document parts. The script at the bottom makes some redistributions of the elements of the page to fit better at smart phone screems.

### left.php

[includes/documentparts/left.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/left.php)

That is the left column. It includes the catalogbox file.

### catgbox.php

[includes/documentparts/catgbox.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/catgbox.php)

Whe have some document parts and inside some templates. And then at the botom there is a "script".

The catalog box includes a head. The script select the node for the head title and replace the span element with that content. Next operations we make is to get the category root and load the categories. That is the same we made with the websections. But now at the document flow script we just get the root and copy the relationship but we doesn't load the children. We have choose to load the children in a template. There are two templates nested. The outer one is loaded inside the cell by the refreshView operation at the bottom script. This one load the children (categories) and make the refreshChildrenView over the table with the nested template that represents a row. Notice that refreshChildrenView second argument selector gets a template that seems the outer one but as we have already loaded the outer template at the cell that template doesn't exists at the work flow at the moment refreshChildrenView works.

Plus filling the category name throgh the "category template" it sets the onclick to load the subcategories and then show them at the central part of the document. The template used to show subcategories include also the template to show the items (or products). That templated is present at that file but we insert it by the include directive to make the document shorter. Lets look at that template.

### catalog.php

[includes/templates/catalog.php](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/catalog.php)

We got to show the flaps (subcategories). That is for thisNode.refreshChildrenView(thisElement, thisElemen...
It fill the container "div" style="dis... with the flap template and then select first flap so the items of the flap (the products) will be showed.

The flap template fill the flap text content ("a" tag) and sets the onclick operation. That will be loading the items then refreshing about the item template: `items.refreshChildrenView()`. Notice we set the container and the template in advance to call refreshChildrenView.

The item template performs a row and fill the elements about the item properties. Lets skeep the part about the image that uploads an image by now.

The button add item calls the cart procedure "additem".



### center.php

[includes/documentparts/left.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/left.php)

That is the center part. Here it is the element centralcontent that will be the container of the main content of the page.

### right.php

[includes/documentparts/right.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/right.php)

That includes:

### logbox.php

[includes/documentparts/logbox.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/logbox.php)

Again the same structure: div, template, script.

This template has some dificulty cause it contents change depending on user status (if user is loged in or not). Also the actions performed can change depending on this.

User object script:

[includes/javascript/user.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/user.js)

### cartbox.php

[includes/documentparts/cartbox.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/cartbox.php)

Again we got the same structure: "div" element, "template" and "script". Script is runing independently (no template) so the var mycart is being a global one. We will be able to access it later. We remind there are already some global vars we should take in account: websectionsroot, myalert, webuser and mycart.

As we did at the toph1.php we catch the node that contains the cartbox title text. And then refreshView: set the div filled with the template content. First part of the template is to fill the title of the cartbox. Second is about mostly about settig the mycart node cartboxitems with the information about the container and the template: itemlisttp. So this information is saved on node cartboxitems and later calls to cartboxitems.refresh... will regard to the container table just above the script and the itemlisttp. But it actually does not fill the cart so the cart is empty when loading the page.

The itemlisttp template is the row that is printed (appended) for each cart item element. The iformation that fills with is quantity, item name and item price. It has also a funcionality to remove items of the cart that is the script about.

The next is about the checkout button. Fill the label for the checkout button. And set the clickon to the mycart.tocheckout function.

This is the cart object definition:
[includes/javascript/cart.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/cart.js)

### Other parts

We have cover most of the web page parts or blocks that comes at first load. The rest is about the login, the administration facilities, the order administration and the checkout process.

Previous: [Quick Start Guide (Developers)](./Quick-Start-Guide-(Developers))
