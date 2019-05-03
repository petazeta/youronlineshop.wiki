- **How could I log in with the administration's user?**

Admin user is webadmin. Initial password is the same: webadmin. This user can modify a lot of web page alements as well as the products catalog.

- **What about the orders?**

The orders made by users are saved and can be accessed with the orders administrator user: ordersadmin, password: ordersadmin. Once logged in click at show orders button. This user can modify some orders elements.

- **What about the checkout steps elements administration?**

the checkout step elements administration is posible by logged in with user webadmin. Then you can edit the elements at the checkout process as well as payment types, etc...

You can also decide to avoid some checkout steps in the checkout process by editing file [javascript/config.js](https://github.com/petazeta/youronlineshop/blob/master/javascript/config.js)

- **How could I change the page header background?**

If you look into [includes/documentparts/top.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/top.php), you will see the styling class "topimage". So check the css [includes/css/main.css](https://github.com/petazeta/youronlineshop/blob/master/includes/css/main.css) and look for it. Then you either change the css or change the top.php document.

- **How could I change the logo at the right column?**

You must do it manually by changing file: images/logo.png. Also you can change file [includes/documentparts/logo.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/logo.php) if you need html edition for the logo. And for the browser icon, file is: favicon.ico.

- **How could I change the page default theme?**

There isn't any other themes available. You can modify yourself some of the page look by editing the css and/or changing files at [includes/documentparts](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/) and [includes/templates](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/) folders. Look after the **script** elements so they are defining web behavior and filling elements. Specially look after the templates' scripts position, so the script element position is related to the element it refers to.

- **How can I give text formatting to the pages at the menus?**

There isn't a tool for that purpose but you can format text with some word editor and copy-paste it. The web browser keeps the text formatting and introduces it in HTML form. That also works for copying content from web pages and itroducing them at the pages.

For mastering the HTML content you must edit it directly at the database (table domelements).

- **How can I add or change fields to the address?**

You just change the address fields (add, remove or name modification) at the database table "addresses". Some of the address fields comes from "usersdata" table.

- **How can I change the site language?**

The is a default language: en. You either change language code 'en' for the language code you want and change page content in that language or add a new language code and change the content for that language. You must log in with the administrator user: webadmin/webadmin.

- **How can I change users names, passwords and privileges?**

The more straight forward way for doing it is through [DbManager](https://sourceforge.net/projects/freshhh-dbmanager/). Once installed you must click database table "users" and change them. For privileges get to "userstypes" relationship. Otherwise you change data at the database directly. Password is encrypted.

- **How can I change admin password?**

To change admin password you should, by now, doing manually. You must get into the database record where the passord is saved and change it. As password is encrypted I suggest you to sign in as a new user and write your password there so you will be able to copy and paste the encryption result.

- **How can I enable the paypal account for the payment process?**

You must add your email in the required parameter. That parameter can be accessed by getting to the checkout payment step logged in as webadmin.

- **How can I change page text content that isn't editable by web administrator?**

Some extra edition elements that can not be reached as a web user can be accessed by cicking the **Extra Elements** button that will appear at the left bar just after log in as webadmin.

Also you can use [DbManager](https://sourceforge.net/projects/freshhh-dbmanager/), edit database directly (table domelements) or you may look at files at "templates" and "documentparts" folders.

- **How can I get a link of some inside page content?**

Some web page content as that from the menus can be accessed with the url: "index.php?menu=367" where 367 is just a menu number example, check your site menu numbers.

For internal purpose use a code like this:

```
<script>
  (new Node()).refreshView(document.getElementById("container_id"), "templates/your-content.php");
</script>
```

- **How can I contact for more information?**

**USE** [SOURCEFORGE FORUMS](https://sourceforge.net/p/youronlineshop/discussion/?source=navbar) or email me: melchorherrera@gmail.com.

Next: [Quick Start Guide (Developers)](./Quick-Start-Guide-(Developers))

Previous: [Getting Started](./Getting-Started)
