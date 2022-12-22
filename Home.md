Welcome to the bootstrap_learn wiki!

https://www.w3schools.com/bootstrap5/bootstrap_containers.php

# 1. Containers

<div class="container-fluid pt-5"></div>

.container-fluid - class to create a full width container, that will always span the entire width of the screen.

pt-5 - means "add a large top padding.


<div class="container p-5 my-5 border">  - This container has a border and some extra padding and margins.

my-5 - set margin top and bottom
border - just a simple border


<div class="container p-5 my-5 bg-dark text-white">  - This container has a dark background color and a white text, and some extra padding and margins.

bg-dark - dark background 
text-white - white text

<div class="container p-5 my-5 bg-primary text-white">  -  This container has a blue background color and a white text, and some extra padding and margins.

bg-primary - blue background color

<div class="container pt-5"></div>  -  By default, containers have left and right padding, with no top or bottom padding. Therefore, we often use spacing utilities, such as extra padding and margins to make them look even better. For example, .pt-5 means "add a large top padding"




## Responsive Containers

You can also use the .container-sm|md|lg|xl classes to determine when the container should be responsive.

<div class="container-sm border">.container-sm</div>
<div class="container-md mt-3 border">.container-md</div>
<div class="container-lg mt-3 border">.container-lg</div>
<div class="container-xl mt-3 border">.container-xl</div>
<div class="container-xxl mt-3 border">.container-xxl</div>


2. Images

<img src="cinqueterre.jpg" class="rounded" alt="Cinque Terre"> -- .rounded class adds rounded corners to an image:

<img src="cinqueterre.jpg" class="rounded-circle" alt="Cinque Terre"> -- .rounded-circle class shapes the image to a circle:

<img src="paris.jpg" class="float-start">  - Use the float classes to float the image to the left or to the right

<img src="paris.jpg" class="float-end"> - Use the float classes to float the image to the left or to the right

Example 👍 

<div class="container mt-3">   --  mt-3  margin top 3 
  <h2>Thumbnail</h2>
  <p>The .img-thumbnail class creates a thumbnail of the image:</p>            
  <img src="cinqueterre.jpg" class="img-thumbnail" alt="Cinque Terre" width="304" height="236"> 
</div>


<img src="paris.jpg" class="mx-auto d-block" style="width:50%">  -- Center an image by adding the utility classes .mx-auto (margin:auto) and .d-block (display:block) to the image:

# Responsive Images

<img class="img-fluid" src="ny.jpg" alt="New York">  -- Images come in all sizes. So do screens. Responsive images automatically adjust to fit the size of the screen.

The .img-fluid class applies max-width: 100%; and height: auto; to the image:


