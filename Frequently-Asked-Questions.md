- **How could I change the page header background?**

If you look into [includes/documentparts/top.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/top.php), you will see the styling class "topimage". So check the css [includes/css/main.css](https://github.com/petazeta/youronlineshop/blob/master/includes/css/main.css) and look for it. Then you either change the css or change the top.php document.

- **How could I change the logo at the right column?**

You must do it manually by changing file: images/logo.png and/or file [includes/documentparts/logo.php](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/logo.php). And for the browser icon: favicon.ico.

- **How could I change the page default theme?**

There isn't any other themes available. You can modify yourself some of the page look by editing the css and/or changing files at [includes/documentparts](https://github.com/petazeta/youronlineshop/blob/master/includes/documentparts/) and [includes/templates](https://github.com/petazeta/youronlineshop/blob/master/includes/templates/) folders. Look after the **script** elements so they are defining web behavior and filling elements. Specially look after the templates' scripts position, so the script element position is related to the element it referrs to.

- **How can I give text formatting to the pages at the menus?**

There isn't a tool for that purpose but you can format text with some word editor and copy-paste it. The web browser keeps the text formatting and introduces it in HTML form. That also works for copying content from web pages and itroducing them at the pages.

For mastering the HTML content you must edit it directly at the database (table domelements).

- **How can I add or change fields to the address?**

You just change the address fields (add, remove or name modification) at the database table "addresses". Some of the address fields comes from "usersdata" table.

- **How can I change the site language?**

The is a default language: en. You ethier change language code 'en' for the language code you want and change page content in that language or add a new language code and change the content for that language. You must log in with the administrator user: webadmin/webadmin.

- **How can I change users names, passwords and privileges?**

The more straight forward way for doing it is through [DbManager](https://sourceforge.net/projects/freshhh-dbmanager/). Once installed you must click database table "users" and change them. For privileges get to "userstypes" relationship. Otherwise you change data at the database directly.

- **How can I change page text content that isn't editable by web administrator?**

Use [DbManager](https://sourceforge.net/projects/freshhh-dbmanager/), edit database directly or you may look at files at "templates" and "documentparts" folders. For that in the database: look at the table "domelements".

- **How can I get a link of some inside page content?**

There isn't a way to get an external URL that would directly bring to a page content. For internal purpose use a code like this:

```
<script>
  (new Node()).refreshView(document.getElementById("container_id"), "includes/templates/your-content.php");
</script>
```

- **How can I contact for more information?**

**USE** [SOURCEFORGE FORUMS](https://sourceforge.net/p/youronlineshop/discussion/?source=navbar).

Next: [Quick Start Guide (Developers)](./Quick-Start-Guide-(Developers))

Previous: [Getting Started](./Getting-Started)
