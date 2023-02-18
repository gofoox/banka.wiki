<?php
$servername = "localhost";
$username = "cpe0003";
$password = "Goal1452@";
$db_name = "cpe0003";

// Create connection
$conn = new mysqli($servername, $username, $password, $db_name);

// Check connection
if ($conn->connect_error) {
  die("Connection failed: " . $conn->connect_error);
}

$id=$_POST["id"];
$name=$_POST["name"];
$age=$_POST["age"];
$gender=$_POST["gender"];
$marry_status=$_POST["marry_status"];

print("ID:$id<br>");
print("Name:$name<br>");
print("Age:$age<br>");
print("Gender:$gender<br>");
print("Marry Status:$marry_status<br>");
?>
