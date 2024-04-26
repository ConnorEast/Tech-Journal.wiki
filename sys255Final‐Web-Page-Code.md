Document: Mysql.php 




***
### Document: modules.php 




***

### Document: header.php 
<?php  
echo '  
<!DOCTYPE html>  
<head>  
<title>Sys255 Web Page</title>  
<link rel="stylesheet" href="styles.css">  
</head>';  
?>  

***
### Document: index.php  
<?php  
Include 'header.php';  
$name = "Connor East";  
echo "   
<nav class='navigationbar'>  
<h1>".$name."'s Site </h1>  
<span class='links'>  
<a href='sys255benjaminpond.com'> Benjamin's Site. </a>  
<a href ='sys255kerryallen.com'> Kerry's Site. </a>  
<a href ='sys255morganrees.com'> Morgan's Site. </a>  
</span>  
</nav>  
";  
?>  



***
### Document: styles.css  
body{  
background-image:linear-gradient(180deg,#998884, #998884, #736462);  
background-repeat:no-repeat;  
background-size:cover;  
height:100vh;  
margin:0;  
padding:0;  
}  
.navigationbar{  
background-color:#492f2f;  
color: #edf0ed;  
display:flex;  
flex-direction:row;  
justify-content:space-between;  
align-items:center;  
border-bottom: 3px solid black;  
box-shadow: black 2px 2px 12px;  
}  
.navigationbar > h1{  
margin-left:5%;  
}  
.links > a{  
color: #edf0ed;  
width:100px;  
text-decoration:none;  
font-size: 20px;  
height:100px;  
padding-right:20px;  
opacity:.8;  
}  
.links >a:hover{  
opacity:1;  
cursor:pointer;  
transition:.6s;  
text-shadow:black 1px 1px;  
}  




***


