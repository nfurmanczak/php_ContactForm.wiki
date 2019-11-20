The php_ContactForm project is a simple example for a PHP form with HTML5, plain javascript, Bootstrap and jQuery.
The form should show how user input can be read, validated and stored in a SQL database using PHP and Javascript and also displayed in a HTML table. 

***

### Connect to a MySQL or MariaDB database with PHP 7.x mysqli 

As a first step we need a connection to the sql database. The best way in PHP 7.x is to use the function mysqli. This function can be used both OOP (object oriented) or procedural. In this example, mysqli is used only used procedurally. For the connection we need the address of the database, username, password and the name of the database. The connection is stored in the variable $link. For all actions (select, insert, ...) the variable $ link must be used. 

```
<?php 
  $link = mysqli_connect("localhost", "username", "password", "database_name"); 
?>
```
More information: [https://www.php.net/manual/en/mysqli.quickstart.connections.php](https://www.php.net/manual/en/mysqli.quickstart.connections.php)