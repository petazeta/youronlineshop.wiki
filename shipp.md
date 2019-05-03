# The shipping types facility project

## Introduction

This is a description of the steps followed to develop the YOS project: shipping types facility.

We want to add a step at the purchase process for the shipping type selection. This will allow users to choose between some shipping types options. This new characteristic will require some database changes and of course some new code.

## Database tables

We will need a database table to record the shippping types and thier characteristics.  Text elements must be recorded in a different table for the web site languages replication. This secondary table is named with "data" at the end.

```
shippingtypes: id / image / delay_hours / price / _shippingtypes /_shippingtypes_position
shippingtypesdata: id / name / description / _shippingtypes / _languages
```
Last shippingtypes table fields are for managing shippingtypes elements for webadmin within the web.

Apart from these tables we have to make the asotiation between the order and the shipping type. But instead of making an asotiation between orders table and shippingtypes table we prefer to create a new  table, ordershippingtypes table, to record the order shipping type characteristics. This way if we as administrator change the sippingtypes characteristics, this change will not affect the orders just done because the shipping characteristics are recordered in another table.

```
ordershippingtypes: id / name /delay_hours / price / _orders
```

The last two columns at the table shippingtypesdata are the foreign keys referrers. We follow the rule of naming foreign keys referrers columns with the same name of the table it referrers to and with the chararcter "_" at the begining. They usually referrer to the column named "id" (primary key) of the referred tables.

This is the Sql script for creating the tables and the referrences:

```
CREATE TABLE IF NOT EXISTS `shippingtypes` (
`id` int(11) NOT NULL,
  `image` varchar(60) COLLATE utf8mb4_unicode_ci NOT NULL,
  `delay_hours` int(11) NOT NULL,
  `price` decimal(10,2) NOT NULL,
  `_shippingtypes` int(11) DEFAULT NULL,
  `_shippingtypes_position` int(11) NOT NULL
);

CREATE TABLE IF NOT EXISTS `shippingtypesdata` (
`id` int(11) NOT NULL,
  `name` varchar(60) COLLATE utf8mb4_unicode_ci NOT NULL,
  `description` varchar(200) COLLATE utf8mb4_unicode_ci NOT NULL,
  `_shippingtypes` int(11) DEFAULT NULL,
  `_languages` int(11) DEFAULT NULL
);

ALTER TABLE `shippingtypes`
ADD CONSTRAINT `shippingtypes_ibfk_1` FOREIGN KEY (`_shippingtypes`) REFERENCES `shippingtypes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

ALTER TABLE `shippingtypesdata`
ADD CONSTRAINT `shippingtypesdata_ibfk_3` FOREIGN KEY (`_shippingtypes`) REFERENCES `shippingtypes` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
ADD CONSTRAINT `shippingtypesdata_ibfk_4` FOREIGN KEY (`_languages`) REFERENCES `languages` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

```
ordershippingtypes is the table that makes record of the shipping type selected in an order. The orders id is therefore a compulsatory field. Shipping type name and price is also necesary.

Once we have an idea of what data we are going to manage we can start thinking in the scripts we will need to make this function to work. The shopping proccess untill now has two steps. Step one is performed mainly by the script at the template checkout1.php and it is about showing the shopping cart. Then there is step two (checkout2.php) that shows the delivering address and allows to change it. Then by clicking finish order it will bring you to the user area (loggedindata.php). So now we need to introduce a new step at the checkout process for the shipping feature. So we will need to change the script checkout2.php to bring the user to the shipping step. And then we have to make a new script, lets say checkout3.php template, that will perform the shipping module actions, that's it, show the available shippings options and make the asociation with the current order. That means that we will need to make some database changes to the order table in order to asociate the order with the shipping type. We may just need to add one column that will refer to the shippingtype.

```
CREATE TABLE IF NOT EXISTS `ordershippingtypes` (
`id` int(11) NOT NULL,
  `name` varchar(60) COLLATE utf8mb4_unicode_ci NOT NULL,
  `delay_hours` int(11) NOT NULL,
  `price` decimal(10,2) NOT NULL,
  `_orders` int(11) DEFAULT NULL
);

ALTER TABLE `ordershippingtypes`
ADD CONSTRAINT `ordershippingtypes_ibfk_1` FOREIGN KEY (`_orders`) REFERENCES `orders` (`id`) ON DELETE CASCADE ON UPDATE CASCADE;

```

As well there is the shipping type selection facility for users, so there must be a web-admin facility in order to make modifications in the sipping types(1). This is not much of a problem cause the same facility is used several times to make modifications as web-admin in the catalog, etc... So we can develop this easyly if we just make that this facility appears on its place when user is user-admin. That means the webadmin must make an order and get to the shipping type step so it can make modifications at that step. In order to make easy the administration of the shipping types for the web admin it is better if we organize the shippingtypes herarchicaly (as the categories are). This also will allow us to include the usual software for this element and also easyly be able to give a short position to the shipping types so it will appear at the purchase step in the secuence the web admin prefer.

The columns at the table shippingtypes: _shippingtypes and _shippingtypes_position are for this purpose. First column should be a foreign key for the id column.

(1)That can also be done by dbmanager

## Security policy

Now that we have new tables we got to check about the security involved to database. File includes/safety.php. Then add the table "TABLE_ORDERSHIPPINGTYPES" to the private tables so it will not be allowed for general requests.

## Code

### checkout2.php

Now we want to change the finish button so it brings users to the shipping type selection step. At checkout2.php script we see the following line at the script attached to the button:

```
webuser.refreshView(document.getElementById("centralcontent"), "includes/templates/loggedindata.php");
```

This is the code that bring the user to the login area when finishing the order. The script says that the template loggeedindata should be loaded and it is sending data from webuser to the template script. Now we will move not to the logged in area but to the new script. So the line should be:

```
(new Node()).refreshView(document.getElementById("centralcontent"),"includes/templates/checkout3.php");
```

We can see that we are not sending webuser information to the template but we use a new Node for the operation.

Also we have to change the button label from "finish order" to "Continue »". The label printing operation is made by the line:

```
var buttonLabel=thisNode.getNextChild({"name":"chkt2next"}).getRelationship({name:"domelementsdata"}).getChild();
```

In our case the best solution is to change the database content of chkt1next element. Text content is usually saved at the database in the tables "domelements" and "domelementsdata". To get to this record at the database the best way is using dbmanager utilility. We open dbmanager and then click at domelements button. We will get to the contents and then navigate throuh them untill we get to chkt2next.

```
root -> labels -> middle -> chekout -> chkt2next
```

Now we go for "Relationship: domelementsdata" and then we change the text content.

### checkout3.php

This will be the new template for the shipping type facility. We can start by checking checkout1 and checkout2 templates to get useful information. These templates sctructure is as follow: There is a wraping template element and then inside it there is a template element (with more elements inside), a div element and a script element. The script element code is just to fill the template element with the information and prompting it inside of the div element. This is inuse structure in YOS development process. We will follow this structure for checkout3.php. The file checkout3.php is the same (or very similar) to the other checkout templates. What makes it different is the central information, that is, the selection element for the shipping type.

We create de database records with the text information for the head notice and the process button through dbmanager:

```
root -> labels -> middle -> chekout -> chkt3add
root -> labels -> middle -> chekout -> chkt3next
```

Now we have to design the shipping type selection elements. We can list the shipping type names and when clicked show shipping type characteristics. Once designed the single element we just have to follow the usual YOS development method for linsting elements. We can check how it is done, for example, at the file `templates/useraddress.php`. To design the list elemenet (shipping type) for an admin editable element we can get some references from, for example, `templates/category.php` (single element) `and documentparts/catgbox.php` (prompting the list).

One thing we have to be aware it is that for listing elements, that can be editable, is better to have a father node. That means that we better build a relationship in between table shippingtypes itshelf and create a root node so every shipping type will be a child from this one. This will allow us to make things the same way as usual (categories in the catalog for example).

### shippinglist.php

The shipping listing procedure will follow the structure: table template, div element and the script. The script will use the table as a template to prompt the shipping types in table cells and the div element is the table container (we need a container to display things in it).

The script first loads the shippingtypes table root and then loads the root children including the data related to the selected language. Then it prompts it in the table as cells after inserting some scripts and some elements needed for the administration process. The way it prompts each shipping type is described at file `templates/shippingtype.php`.

### shippingtype.php

To develop this template we can get, as we have said before, the reference of `templates/category.php`. We can "recycle" almost all the code but the action that is happening when clicking the element. When clicking an specific shipping type then that shipping type will be selected. For us that means that we will have to change the order table database record to link it to the correspondent shipping type. This kind of action used to be implemented by the command "add my link". We can see the database command actions full list at the file `request.php`. Before executing this command we have to add the link to the order, that is, add the shippingtype as a children to the order. We can use the method `addChild` for this purpose.

### checkout4.php

We show a summary of the order to comunicate to the customer that the order is complete.

### order.php

We have to make a modification in order to show the order shipping type.

This modification is happening also when changing the order status at the template includes/templates/butsuccessorder.php so we can check that file for reference.

...This file content is still being checked for further analysis...
