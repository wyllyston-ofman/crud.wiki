// join left , gebruiken om tabellen tussen elkaar laten communiceren door ID te vervangen naar gewenst zo als de Naam of schoolnaam.//

https://www.w3schools.com/sql/sql_join_left.asp



// tables , dit is een basis Table formaat (genoeg ) dus je hebt niet meer css nodig dan dit ///

https://www.w3schools.com/html/html_tables.asp


//als database is volledig klaar is belangrijk dat je met deze code gebruikt om een connectie uit te voeren tussen je code en je database , (let op niet vergeten dat de namen over heen moeten komen met jou database anders werkt dit niet !!!!!)

<?php

$servernaam = "localhost";
$dbname = "garage";
$username = "root";
$password = "";

try {
    $conn = new PDO("mysql:host=$servernaam;dbname=$dbname;" , $username, $password);
    $conn->setAttribute(PDO::ATTR_ERRMODE, PDO:: ERRMODE_EXCEPTION);

    //echo "Connectie is gelukt";
}

catch (PDOException $e)
{
    echo "Connectie is mislukt:" . $e->getMessage();
}.



///////////// daarna maakt gebruik van garage opdrachten om spelen, scholen en wedstrijden op te vragen door opdracht read klant !!!!!

