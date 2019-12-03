The php_ContactForm project is a simple example for a PHP form with HTML5, plain javascript, Bootstrap and jQuery.
The form should show how user input can be read, validated and stored in a SQL database using PHP and Javascript and also displayed in a HTML table. 

***

### Connect to a MySQL or MariaDB database with PHP 7.x mysqli 

As a first step we need a connection to the sql database. The best way in PHP 7.x is to use the function mysqli. This function can be used OOP (object oriented) or procedural. In this example, mysqli is only used in the procedural style. For the connection we need the address of the database (IP or hostname), username, password and the name of the database. The connection is stored in the variable $link which will be used for all actions (insert, update, delete, ... ) 

```
<?php 
  $link = mysqli_connect("localhost", "username", "password", "database_name"); 
?>
```
More information: [https://www.php.net/manual/en/mysqli.quickstart.connections.php](https://www.php.net/manual/en/mysqli.quickstart.connections.php)

### Execute SQL Querys with mysqli 

There are several ways to execute a SQL query with mysqli. Depending on the situation you can execute the query directly or use a prepared query for more security. 

This is a easy and short example: 
Store the SQL query in a PHP variable. This variable can be displayed for control via an echo command. So you know exactly which values are stored in the variable $firstname or $lastname. 

```
$insert = "INSERT INTO t1 (fname, lname, age) VALUES('$firstname', '$lastname', '$age')";
echo "$insert <br>"; 
``` 

The SQL query can now be executed with function mysqli_query:  

```
mysqli_query($link, $insert); 
```
The function mysqli_query returns a boolean value. With an if request you can check if the query was executed successfully: 

```
if (mysqli_query($link, $insert)) {
    echo "Success!";
} 
else {
    echo "Error: " . $insert . "<br>" . mysqli_error($link);
}
```

### Display the content from a SQL query into a HTML table 

To read a database you only need a select query. However, the content must then be output via a loop (while or for). Additionally HTML formatting has to be added. 

First we read the content from the database with a select query: 

```
$link = mysqli_connect("localhost", "user", "password", "database");
$select = mysqli_query($link, "select fname, lname, age from person");
```

```
<table class="table table-sm">
<thead>
    <tr>
        <th>Firstname</th>
        <th>Lastname</th>
        <th>Age</th>
     </tr>
</thead>
    <?php
        if (mysqli_num_rows($select) > 0) {
                while ($row = mysqli_fetch_assoc($select)) {
    ?>
        <tr>
            <td> <?php echo $row["fname"]; ?> </td>
            <td> <?php echo $row["lname"]; ?> </td>
            <td> <?php echo $row["age"]; ?> </td>
        </tr>
    <?php
        }
    }
    ?>
```

