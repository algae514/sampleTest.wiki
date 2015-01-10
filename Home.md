Style : 

/* Eric Meyer's CSS Reset */
html, body, div, span, applet, object, iframe,
h1, h2, h3, h4, h5, h6, p, blockquote, pre,
a, abbr, acronym, address, big, cite, code,
del, dfn, em, img, ins, kbd, q, s, samp,
small, strike, strong, sub, sup, tt, var,
b, u, i, center,
dl, dt, dd, ol, ul, li,
fieldset, form, label, legend,
table, caption, tbody, tfoot, thead, tr, th, td,
article, aside, canvas, details, embed,
figure, figcaption, footer, header, hgroup,
menu, nav, output, ruby, section, summary,
time, mark, audio, video {
	margin: 0;
	padding: 0;
	border: 0;
	font-size: 100%;
	font: inherit;
	vertical-align: middle;
}
/* HTML5 display-role reset for older browsers */
article, aside, details, figcaption, figure,
footer, header, hgroup, menu, nav, section {
	display: block;
}
body {
	line-height: 1;
}
ol, ul {
	list-style: none;
}
blockquote, q {
	quotes: none;
}
blockquote:before, blockquote:after,
q:before, q:after {
	content: '';
	content: none;
}
table {
	border-collapse: collapse;
	border-spacing: 0;
}
/* End of Eric Meyer's CSS Reset */

html {
	height: 100%;
}
article, aside, details, figcaption, figure, footer, header, hgroup, main, nav, section, summary {
	display: block;
}
body {
	font: 12px/18px Arial, sans-serif;
	height: 100%;
}
.wrapper {
	width: 100%;
	min-width: 1000px;
	min-height: 100%;
	height: auto !important;
	height: 100%;
}


/* Header
-----------------------------------------------------------------------------*/
.header {
	!height: 70px;
	!background: #FFE680;
}


/* Middle
-----------------------------------------------------------------------------*/
.content {
	padding: 0 0 100px;
	vertical-align : middle;
}




/* Footer
-----------------------------------------------------------------------------*/
.footer {
	margin: -100px auto 0;
	min-width: 1000px;
	height: 40px;
	background: #BFF08E;
	position: relative;
}



.drop_menu {
	!background:#005555;
	padding:15px 15px 15px 15px ;
	margin:15px 15px 15px 15px ;
	list-style-type:none;
	height:30px;
	font-size:40px;
	
}
.drop_menu li { float:left; }
.drop_menu li a {
	padding:9px 20px;
	display:block;
	color:#fff;
	text-decoration:none;
	font:12px arial, verdana, sans-serif;
}

/* Submenu */
.drop_menu ul {
	position:absolute;
	left:-9999px;
	top:-9999px;
	list-style-type:none;
}
.drop_menu li:hover { position:relative; background:#5FD367; }
.drop_menu li:hover ul {
	left:0px;
	top:30px;
	background:#5FD367;
	padding:0px;
}

.drop_menu li:hover ul li a {
	padding:5px;
	display:block;
	width:168px;
	text-indent:15px;
	background-color:#5FD367;
}
.drop_menu li:hover ul li a:hover { background:#005555; }




.content1 , .content2 , .content3 { 

overflow-y:scroll;
align:center;
text-align: center;
position: relative;
top: 5%;
left: 5%;
!right: 50%
!bottom: 50%

-ms-transform: translate(-50%);
-webkit-transform: translate(-50%);
transform: translate(-50%);



}





.drop_menu1 , .drop_menu2 , .drop_menu3 { 
align:center;

}
















HTML :




<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8" />
	<!--[if lt IE 9]><script src="http://html5shiv.googlecode.com/svn/trunk/html5.js"></script><![endif]-->
	<title></title>
	<meta name="keywords" content="" />
	<meta name="description" content="" />
	<link href="style.css" rel="stylesheet">
	<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>

	<script src="styleHelper.js"></script>








</head>

<body>

<div class="wrapper">

	<header class="header">
<nav>


<div class="drop_menu">
<span class="drop_menu1" >Home</span>
<span class="drop_menu2" >Courses</span>
<span class="drop_menu3" >About us</span>


</div>

</nav>

	</header><!-- .header-->

	<main class="content">




<div class="content1">


say somethingn that you like as content 1
</div>


<div class="content2">

content 2 content 2 content 2 content 2 content 2 content 2

</div>

<div class="content3">

and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>
and this is the last contentand this is the last contentand this is the last contentand this is the last contentand this is the last content </br>


</div>






	</main><!-- .content -->

</div><!-- .wrapper -->


</body>
</html>










JS : 




// startingn min show off ... START



var totalMenuItems = 0;


	$(document).ready(function(){


totalMenuItems = $('.drop_menu').children().length;

		styleMenu(1);
		styleContent(1)



	  $(".drop_menu1").click(function(){
		styleMenu(1);
		styleContent(1)

	  });

	  $(".drop_menu2").click(function(){
		styleMenu(2);
		styleContent(2)

	  });

	  $(".drop_menu3").click(function(){
		styleMenu(3);
		styleContent(3)

	  });


	  });




function styleContent(currentClicked){
var classId  = '.content'+currentClicked;



for(var i=1;i<=totalMenuItems;i++){
			if(currentClicked!=i){
				selectedContentStyle('.content'+i,false);
			}
	    }
	    
	    
	    selectedContentStyle(classId,true);




}




	function selectedContentStyle(classId,isSelected){
		if(isSelected){
// style selected content here

$(classId).fadeIn("slow");
//$(classId).css("background-color","red");


}
else{

$(classId).hide();
//$(classId).fadeOut("slow");
//$(classId).css("background-color","green");

	}
}



	function styleMenu(currentClicked){
	var classId  = '.drop_menu'+currentClicked;
	    for(var i=1;i<=totalMenuItems;i++){
			if(currentClicked!=i){
				selectedmenuStyle('.drop_menu'+i,false);
			}else{
				selectedmenuStyle('.drop_menu'+i,true);
			}
	    }

	}



	function selectedmenuStyle(classId,isSelected){
if(isSelected){

// style selected menu here

$(classId).css("background-color","red");


}
else{

$(classId).css("background-color","green");

}


	}




// startingn min show off ... END






