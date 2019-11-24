## 1. Introduction

The YOS software comes with [FRESHHH](https://sourceforge.net/p/hierarnodesys/) engine. This system is a framework for developing web applications. It enforces Ajax, ORM, nested elements, templates and content loading through JSON transfers.

## 2. The templates hit

This code is a lot about templates. You will find templates several times at the code. Dom "template" tag is used and its content has to do with the document layout, database elements related to the contents and with the Dom element behavior. That's a great thing so yo can manage the programming work flow by modules. Another great thing of this software is that you don't need to touch the back-end (php) to create or modify any application. Everything you need is made at the front-end (javascript/browser). Once the web is loaded by the browser there is no reason to connect to the server (back-end) again except to make database requests. And those are made hidden through Ajax Json request so user didn't even notice about it. The result is a web that behaves like a desktop aplication.

Lets see an example:

["domelement" template at includes/templates/menu.php](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/menu.php)

This is the template that has been used to show each "menu" at the nav bar.

The main subject here is to prompt the menu name. The instruction for it is at this line: `this.getChild().writeProperty(thisElement);`. That means we fill the HTML element "thisElement" with the value of the node "this.getChild()" alone property.

Let's make a further analysis. Before prompting the content we need to access to the database to collect it. For it is the following line: `thisNode.getRelationship("domelementsdata").loadfromhttp({action:"load my children", language: webuser.extra.language.properties.id}, function(){`.

What is "thisNode"? "thisNode" is the node of the menu. There is a node for each menu and we iterate for the menus with the template, so "thisNode" is the actual menu node. But there are also another nodes that contains information inside the menu nodes. That nodes contains the text content for every specified languages. So that line is collecting the menu name at the current language. the "function()" thing due we need to wait for the database so next procedures are executed after the collecting and for then we send the following procedures in a function and not in following lines.

What about the lines bellow the writeProperty thing? That lines are for add the administration area buttons that are displayed to be able to modify the menus when webadmin is logged in.

Next we got the click event linstener. This is for charging the menu content when a menu is clicked and then prompting at the central page content. For it is the following line: `this.refreshChildrenView(pageframe, "includes/templates/paragraph.php");`. Here the refreshChildrenView method prompt each paragraph inside a specific menu in some HTML container and format it with the paragraph.php template instructions.

Summarizing we get templates that acts like formating elements as well as action elements that can as well load more templates. "thisNode" and "thisElement" are key vars that in a template referres to: "thisNode" -> the actual node and "thisElement" -> the element above the script, that for the menu.php example is the anchor or A tag element.

## 3. The data node structure and the template system

Javascript objects are used here as nodes that contains information. The node structure is in tree mode: there is a root and then branches. It is similar to the Dom structure but meanwhile the Dom has to do just with the document view, our node structure deals with data. That may increase the level of complexity of the tree. Now, parents can't have just any node as a child but for example: a node parent "user", will not have childs like "items". "Orders" will have childs like "items" and "users" could have childs like "orders". This is the usual relational database model.

To find out which parents comes with which children there is a relationships definition. Each relationship brings a table parent with its table children.

You can check the node structure by using the develpers tools of your browser and typing 
"domelementsroot" at the console. Then you can navigate through the node system checking the node structure. Also I recomend you to check some of the console exercises that you can find at the last manual chapter.

At the node structure the "relationship" becomes a node object as well but it will not contain the data. It will be the link. For example, the database table users will have relationships with database table addresses and database table users_types. When we load one user we can load its relationships also, and the children from that relationships will be the addresses of that user and its user_type.

Lets look further to the navigation bar menus elements code. The menus template code is above and the code that previously load that templates is at:

[includes/documentparts/menus.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/menus.php)

At the code we see the menus container that is the "nav" element and the script. The script loads the menus content `load my tree` at the databases "domelements" and "domelementsdata".

The menus elements are collected from the database table "domelements". And the menus elements text content are collected from the database table "domelementsdata" cause there are a different text content depending from each language.

Several web content is in those tables and as we have indicated it is organized in a tree way. We can navigate through the tree to get the purposed content. You can do it through [DbManager Demo](https://freshhh-dbmanager.sourceforge.io/sample/). Check elements at the table "domelements". The menus the path is:

domelements -> root -> texts -> nav

Once data is collected it shows it through `refreshChildrenView` method at the bottom. It takes the nav container and the menu.php teplate and append the menus at the container. You can see that after append them it clicks at the first menu, that is why when you load page first time, first menu is active.

Lets take a look now at the relational node structure. You should have figured out alredy how it is.

Nodes objects are linked between them throughout a relational node named **NodeFemale**. Parent and child nodes form them are named **NodeMale**. The relational nodes hold children while the normal ones hold relationships. From a relationship between a "maleNode" and a "femaleNode" comes the children.

Lets see the scheme:

<pre>
					NodeFemale                      (parentNode)
					    |                                ^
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

Object nodes of type male will have relationships and female nodes will have children. And the in the oposit way: male nodes will get to parentNodes and female ones will get to partnerNodes. This is the terminology used for the node structure.

**To start loading an element (node) we get the father and mother and then we can load it as a children of the mother**.

Usually the opeartion of loading a node is performed by the `loadfromhttp` method. `loadfromhttp` arguments are:
- Arguments' object: It has properties like Action and another optional arguments. Action defines with action is taking for example "load my children" or "load my relationships".
- Optional function. This function will be executed when the previous action has been performed. As it takes time cause it is an XMLHttpRequest.

`loadfromhttp` loads in the node object the operation result. For example it loads the children or the relationships.

`refreshChildenView` is also taking an optional argument that is a function. It will execute also the optional function at the end.

As you should have noticed in the templates usually there are scripts. That scripts are executed at the templates appending time and there are two variables that we can be accessed from the templates scripts: "thisNode" and "thisElement". "thisNode" refers to the node that contains the information at its properties, it is like a database record, each property corresponds to a record column. The "thisElement" object is the inmediatly above Dom element (above from the script). This way we uslually got a dom element container and a script that performs the filling but also some more actions several times.

Some templates files are in the "includes/templates" folder and some are inside the files at "includes/documentsparts" folder.

The page document begins at index.php and loads parts that are located at "includes/documentparts" folder. Only files that can be directly accesed for http request should be at the root folder. The rest are located in inside folders.

## 4. The node object

As you should have noticed, until now we almost didn't mention any php code. That is a great thing of YOS, that you could do nearly everything at the front end, no need to worry for the back end. The back end is generally served to send request from nodes, and that code doesn't need any modification for normal procedures.

The node object definition is at:

[includes/javascript/nodes.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/nodes.js)

**Node properties:**

- properties

These are the fields of the node database record.

- parentNode, partnerNode

The parent node for males and partnerNode for females.

- children, relationships

Children for females and relationships for males.

**Node methods:**

### writeProperty method

It sets a Domelement content with some properties of the node object. If the property is not indicated the first property (excluding id property) is the default.

### refreshChildrenView method

It is called by a NodeFemale node. It appends one template for each child element. Each template is fulfilled with the child data or whatever actions are planned at the scripts of the template.

### loadfromhttp method

It loads the resulting of the specified action. Some action examples are: load my children, load my relationships, load myself, delete myself, add myself, update my properties...

### refreshView method

Similar to refreshChildrenView but this time the node object is male and the performed actions are over itself not its children.

### setView method

Similar to refreshView but in this case the argument is an already appended element. It will refresh it.

### load and loadasc methods

These methos copy the data from one node inside another. Meanwhile load inserts the data of the descendent nodes loadasc insert the data for the ascendent ones. It is like cloning nodes.

### addEventListener method (removeEventListener)

This is to add some kind of action (function) when an event happends. `node.addEventListener(eventname, function)`. The event should have happened at the specific node that calls the method not any other.

`removeEventListener(event, id)` will remove some listener.

### getRelationship, getChild and getNextChild methods

The first one is for NodeMale to get one of its relationship by giving the name of the relationship. The second is for the NodeFemale to get one if its children by giving also some property value. The third one is like "getChild" but it is called by a male node and it takes by default its first relationship. That way we skip the getRelationship step.

## 6. The index.php.

[index.php](https://github.com/petazeta/youronlineshop/blob/master/index.php)

The index.php file is where everything began. So we must look at it carefully. First we got the usual HTML tag and then is the head. There is the usual meta and then there is a the one for mobil devices that describe how mobil devices should scale the page for their small screens. We say that they shouldn't reduce it: we will relocate page elements lately on for this kind of devices. Then there is the title that is void cause it will be defined later on. Then there is the scripts, we will discuse about it later. That's is the most important about head. Then there is the body.

At the body there is a script. There is some function definitions and then we create global variables: `webuser` and `myalert`. Then a message to notice there is some loading actions in progress is showed.

The loading actions are the following procedures. We load some domelements text that is in the database. This way that text will be available for templates. These texts are organized in a tree that has a root and then it brings to two branches. One branch is "labels" and the other is "texts". The branch "labels" is the one we are insterested to. It contains a lot of labels of web page elements. So we go to loading everything after this branch. But after we must get the root. For getting a root we need a relationship that is between the same table and then we command "load root". It will load the free element (not linked up) of the table. Now that we got the root we go for the branch by command "load my relationships" following by "load my children" and then we will get the element "labels" That is the node of we were searching for. Now that we are at the correct branch position we go for loading the following elements tree. That is by the command "load my tree".

After loading this we save it at the global variable labelsRoot and then we go to load the user session. The line `this.dispatchEvent("loadses")` is for activating a flag because some procedures in followings scripts will start after this flag activation. Once the session is loaded we remove the "loading" screen message.

The myalert var can prompt new messanges or we can create new Alert objects for doing so. The alert object definition is at the [includes/javascript/alert.js](https://github.com/petazeta/youronlineshop/blob/master/includes/javascript/alert.js) script.

<<<<<<<<<<<<<<<<<<<<< Still Under construction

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

### Database

![relational db](http://youronlineshop.sourceforge.net/temp/relationships.png)

Previous: [Quick Start Guide (Developers)](./Quick-Start-Guide-(Developers))

## Code examples/exercises for the console

In the console of your browser (developers tools) you can type some actions to interact with the program. For example:

- languages.children[0].loadfromhttp({action: "load my tree"});

// It loads the entire data of the page of the main language. Then you can type languages.children[0] to navigate for the language node data.
- myalert.showalert("hola"); // It shows an alert.

- myalert.hidealert(); // to hide the alert.
