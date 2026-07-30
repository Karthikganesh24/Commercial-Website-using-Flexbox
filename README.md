# Commercial-Website-using-FlexboxEx02 Commercial Website
# Ex02 Commercial Website
## Date:27/7/26
# AIM
To create a commercial website using CSS Flexbox.

# ALGORITHM
## STEP 1
Create an HTML file (index.html)

## STEP 2
Create a CSS file (style.css)

## STEP 3
Include a navigation bar with links to different sections.

## STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

## STEP 5
Include social media links at the footer with copyright information.

## STEP 6
Define global styles for fonts, colors, and layout.

## STEP 7
Style the header, navigation bar, and sections.

## STEP 8
Use Flexbox for layout design.

## STEP 9
Add hover effects and transitions for interactivity.

## STEP 10
Add Images and Media.

## STEP 11
Use optimized images for a professional look.

## STEP 12
Open the HTML file in a browser to check layout and functionality.

## STEP 13
Fix styling issues and refine content placement.

## STEP 14
Deploy the website.

## STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM
#### HTML CODE:

```
<!DOCTYPE html>
<html lang="en">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>KartZone - Online Shopping</title>

<link rel="stylesheet" href="style.css">

</head>


<body>


<!-- Header -->

<header>

<div class="logo">
    KartZone
</div>


<div class="search">

<input type="text" placeholder="Search products">

<button>
Search
</button>

</div>


<div class="menu">

<a href="#">Login</a>
<a href="#">Cart 🛒</a>

</div>


</header>



<!-- Categories -->

<div class="categories">


<div>
📱 Mobiles
</div>


<div>
💻 Electronics
</div>


<div>
👕 Fashion
</div>


<div>
🏠 Home
</div>


<div>
📚 Books
</div>


<div>
🎮 Gaming
</div>


</div>





<!-- Banner -->

<section class="banner">


<h1>
Mega Shopping Sale
</h1>


<p>
Up to 70% OFF on Electronics and Fashion
</p>


<button>
Shop Now
</button>


</section>





<!-- Products -->

<section class="products">


<h1>
Featured Products
</h1>


<div class="product-container">



<div class="card">


<img src="https://images.unsplash.com/photo-1511707171634-5f897ff02aa9">


<h2>
Smart Phone
</h2>


<p>
Latest Android Smartphone
</p>


<h3>
$499
</h3>


<button>
Buy Now
</button>


</div>





<div class="card">


<img src="https://images.unsplash.com/photo-1496181133206-80ce9b88a853">


<h2>
Laptop
</h2>


<p>
Powerful Performance Laptop
</p>


<h3>
$899
</h3>


<button>
Buy Now
</button>


</div>





<div class="card">


<img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30">


<h2>
Smart Watch
</h2>


<p>
Fitness Smart Watch
</p>


<h3>
$199
</h3>


<button>
Buy Now
</button>


</div>






<div class="card">


<img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff">


<h2>
Shoes
</h2>


<p>
Premium Running Shoes
</p>


<h3>
$99
</h3>


<button>
Buy Now
</button>


</div>



</div>


</section>





<!-- Offers -->


<section class="offers">


<h1>
Today's Deals
</h1>


<div class="deal">


<h2>
Wireless Headphones
</h2>


<p>
50% Discount Available
</p>


</div>



<div class="deal">


<h2>
Gaming Accessories
</h2>


<p>
Best Gaming Experience
</p>


</div>



</section>






<!-- Footer -->


<footer>


<div>

<h3>
About
</h3>

<p>
Online shopping platform
</p>

</div>



<div>

<h3>
Help
</h3>

<p>
Customer Support
</p>

</div>



<div>

<h3>
Contact
</h3>

<p>
Email: support@kartzone.com
</p>

</div>



</footer>




</body>

</html>
```
#### CSS CODE:
```
*{

margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial;

}


body{

background:#f1f3f6;

}



/* Header */


header{

height:70px;

background:#2874f0;

display:flex;

align-items:center;

justify-content:space-around;

color:white;

}



.logo{

font-size:30px;

font-weight:bold;

}



.search{

display:flex;

width:40%;

}



.search input{

width:100%;

padding:12px;

border:none;

}



.search button{

background:#ff9f00;

color:white;

border:none;

padding:12px 25px;

}



.menu a{

color:white;

text-decoration:none;

margin:15px;

font-size:18px;

}





/* Categories */


.categories{

display:flex;

justify-content:center;

gap:40px;

background:white;

padding:20px;

font-weight:bold;

}



.categories div:hover{

color:#2874f0;

cursor:pointer;

}





/* Banner */


.banner{


height:300px;

background:linear-gradient(
120deg,
#2874f0,
#00c6ff
);


color:white;

display:flex;

flex-direction:column;

justify-content:center;

align-items:center;


}



.banner h1{

font-size:50px;

}


.banner p{

font-size:22px;

margin:20px;

}



.banner button{

padding:15px 40px;

border:none;

background:#ff9f00;

color:white;

font-size:18px;

}





/* Products */


.products{

padding:40px;

}



.products h1{

text-align:center;

margin-bottom:30px;

}



.product-container{

display:flex;

justify-content:center;

gap:30px;

flex-wrap:wrap;

}



.card{

background:white;

width:250px;

padding:20px;

border-radius:10px;

box-shadow:0px 5px 15px #ccc;

text-align:center;

}



.card img{

width:100%;

height:180px;

object-fit:cover;

}



.card h2{

margin:15px;

}



.card h3{

color:green;

font-size:25px;

}



.card button{

background:#2874f0;

color:white;

border:none;

padding:12px 30px;

margin-top:15px;

border-radius:5px;

}





.card:hover{

transform:translateY(-10px);

transition:0.3s;

}





/* Deals */


.offers{

padding:40px;

display:flex;

justify-content:center;

gap:30px;

flex-wrap:wrap;

}



.deal{

background:white;

padding:40px;

width:300px;

border-radius:10px;

box-shadow:0 5px 15px #ccc;

}




/* Footer */


footer{

background:#172337;

color:white;

display:flex;

justify-content:space-around;

padding:40px;

}





/* Mobile */


@media(max-width:768px){


header{

flex-direction:column;

height:auto;

padding:20px;

gap:15px;

}



.search{

width:90%;

}


.categories{

flex-wrap:wrap;

}


.banner h1{

font-size:35px;

}



footer{

flex-direction:column;

gap:20px;

}


}
```

## Output:
![alt text](<Screenshot 2026-07-27 161918-1.png>)

## Result:
The program for creating commercial website using CSS Flexbox is executed successfully.